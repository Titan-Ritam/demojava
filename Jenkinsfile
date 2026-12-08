// Jenkinsfile - builds the project and creates a "Release Details Report" PDF after EVERY
// build (success or failure), then emails it. Runs on Jenkins on Windows, no extra plugins.
// Every build gets its own jar name: demo-app-<version>-b<build number>.jar
// The PDF is made with Google Chrome in headless mode.

pipeline {
    agent any

    environment {
        // Folder OUTSIDE the workspace that remembers the last good jar between builds
        STATE_DIR   = "C:\\jenkins-state\\${JOB_NAME}"
        // Chrome is used for the PDF: Edge refuses to run under the SYSTEM account Jenkins uses
        BROWSER     = "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe"
        ENVIRONMENT = 'Local Jenkins (Windows)'
        // Hardcoded report values - change the text here if needed
        DEPLOY_STRATEGY = 'Jenkins CI build - jar archived as build artifact (no server deployment)'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    env.CURRENT_STAGE = 'Checkout'
                    def scmVars = checkout scm
                    env.PREV_GOOD_COMMIT = scmVars.GIT_PREVIOUS_SUCCESSFUL_COMMIT ?: ''
                }
            }
        }

        stage('Build') {
            steps {
                script {
                    env.CURRENT_STAGE = 'Build'
                    // -Dbuild.number puts the Jenkins build number into the jar name (see pom.xml)
                    // "call" is required: mvn is a .cmd file
                    def rc = bat(returnStatus: true,
                        script: 'call mvn -B clean package -Dbuild.number=%BUILD_NUMBER% > build.log 2>&1')
                    bat 'type build.log'          // still show it in the Jenkins console
                    if (rc != 0) {
                        error "Maven build failed with exit code ${rc}"
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                try {
                    generateReport()
                } catch (e) {
                    echo "Report generation problem (email will still be sent): ${e}"
                }

                // Email the PDF after every build (success or failure).
                emailext(
                    to: 'mondalritam038@gmail.com, saratdar92@gmail.com, akashraks@gmail.com',
                    subject: "[${currentBuild.currentResult}] Release Details Report - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    mimeType: 'text/html',
                    body: """<p>Build <b>${env.JOB_NAME} #${env.BUILD_NUMBER}</b> finished with status
                             <b>${currentBuild.currentResult}</b>.</p>
                             <p>The Release Details Report is attached as a PDF.</p>
                             <p><a href="${env.BUILD_URL}">Open build in Jenkins</a></p>""",
                    attachmentsPattern: "build-report-${env.BUILD_NUMBER}.pdf",
                    attachLog: currentBuild.currentResult != 'SUCCESS'
                )
            }
        }
    }
}

// ---------------------------------------------------------------------------

def esc(s) {
    return (s == null ? '' : s.toString())
        .replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')
}

// Runs a Windows command and returns its output; never fails the build
def run(String cmd) {
    return bat(returnStdout: true, script: "@${cmd} 2>nul & exit /b 0").trim()
}

@NonCPS
def firstMatch(String text, String regex) {
    def m = (text =~ regex)
    return m.find() ? (m.groupCount() > 0 ? m.group(1) : m.group(0)) : null
}

@NonCPS
def changeType(String code) {
    switch (code?.take(1)) {
        case 'A': return 'Added'
        case 'M': return 'Modified'
        case 'D': return 'Deleted'
        case 'R': return 'Renamed'
        default:  return code
    }
}

def generateReport() {
    def status = currentBuild.currentResult          // SUCCESS / FAILURE / UNSTABLE ...
    def ok = (status == 'SUCCESS')

    bat '@if not exist "%STATE_DIR%" mkdir "%STATE_DIR%"'

    // ---- Project info from pom.xml
    def pom = fileExists('pom.xml') ? readFile('pom.xml') : ''
    def projectName = firstMatch(pom, '<name>([^<]+)</name>') ?: env.JOB_NAME
    def artifactId  = firstMatch(pom, '<artifactId>([^<]+)</artifactId>') ?: env.JOB_NAME

    // ---- Last commit
    def author = 'n/a', email = '', sha = 'n/a', subject = '', body = ''
    def gitOut = run('git log -1 --pretty=format:"%%an|%%ae|%%H|%%s"')
    if (gitOut) {
        def p = gitOut.split('\\|', 4)
        author = p[0]; email = p.length > 1 ? p[1] : ''; sha = p.length > 2 ? p[2] : 'n/a'
        subject = p.length > 3 ? p[3] : ''
    }
    body = run('git log -1 --pretty=format:"%%b"')
    def gitTag = run('git describe --tags --exact-match HEAD') ?: 'NA'
    def ticket = firstMatch(subject + ' ' + body, '\\b([A-Z][A-Z0-9]+-\\d+)\\b') ?: 'NA'

    // ---- Files changed since the last successful build (or since the previous commit)
    def range = (env.PREV_GOOD_COMMIT && env.PREV_GOOD_COMMIT != sha) ? "${env.PREV_GOOD_COMMIT}..HEAD" : 'HEAD~1..HEAD'
    def changed = run("git diff --name-status ${range}").readLines().findAll { it.trim() }

    // ---- Previous jar (remembered from the last successful build: "jarName|buildNumber")
    def lastJarFile = "${env.STATE_DIR}\\last-jar.txt"
    def prevJar = null, prevBuild = null
    if (fileExists(lastJarFile)) {
        def saved = readFile(lastJarFile).trim().split('\\|')
        prevJar = saved[0]; prevBuild = saved.length > 1 ? saved[1] : null
    }

    // ---- Current jar
    def jars = run('dir /b target\\*.jar').readLines().findAll { it && !it.startsWith('original-') && !it.contains('-sources') }
    def currentJar = jars ? jars[0].trim() : null
    def jarSize = currentJar ? run("powershell -NoProfile -Command \"'{0:N1} KB' -f ((Get-Item 'target\\${currentJar}').Length/1KB)\"") : ''

    // ---- Dates / misc
    def builtOn   = run('powershell -NoProfile -Command "Get-Date -Format \'dd MMMM yyyy, HH:mm\'"')
    def dateId    = run('powershell -NoProfile -Command "Get-Date -Format yyyyMMdd"')
    def javaVer   = run('java -version 2>&1 | findstr /i "version"').replace('"', '')
    def reportId  = "REL-${artifactId.toUpperCase()}-${dateId}-${env.BUILD_NUMBER}"

    // ---- Error details if the build failed
    def errorText = ''
    if (!ok) {
        if (fileExists('build.log')) {
            def lines = readFile('build.log').readLines()
            def errs = lines.findAll { it.contains('[ERROR]') }
            errorText = (errs ? errs.take(40) : lines.takeRight(40)).join('\n')
        } else {
            errorText = "Build failed in stage '${env.CURRENT_STAGE}' before Maven ran. See the Jenkins console log."
        }
    }

    // ---- Build the HTML (same layout as the Release Details Report template)
    def versionText = (ok && currentJar) ?
        "${currentJar}" + (prevJar ? " (from ${prevJar})" : ' (first build)') :
        "Not produced - build failed" + (prevJar ? " (last good: ${prevJar})" : '')

    def changeSummary = esc(subject) + (body ? '<br/>' + esc(body).replace('\n', '<br/>') : '')

    def fileRows = changed ? changed.collect { line ->
        def parts = line.split('\t')
        "<tr><td>${esc(changeType(parts[0]))}</td><td>${esc(parts[-1])}</td></tr>"
    }.join('\n') : '<tr><td colspan="2">No file changes found for this build</td></tr>'

    def rollback = prevJar ?
        "Yes (previous jar ${prevJar} retained" + (prevBuild ? " in Jenkins build #${prevBuild})" : ')') :
        'No (no earlier successful build)'

    def statusColor = ok ? '#1a7f37' : '#cf222e'

    def html = """<!DOCTYPE html>
<html><head><meta charset="UTF-8"><style>
 @page { size: A4; margin: 18mm 16mm; }
 body { font-family: 'Segoe UI', Arial, sans-serif; color: #222; font-size: 12px; }
 h1 { text-align: center; font-size: 24px; letter-spacing: 1px; margin: 0; }
 .sub { text-align: center; font-size: 14px; margin: 6px 0 10px; }
 hr.rule { border: none; border-top: 2px solid #1f4fbf; margin: 0 0 18px; }
 h2 { color: #1f4fbf; font-size: 16px; margin: 22px 0 8px; }
 table { width: 100%; border-collapse: collapse; }
 th { background: #1f4fbf; color: #fff; text-align: left; padding: 6px 8px; font-weight: 600; }
 td { padding: 6px 8px; border: 1px solid #c9d3ea; vertical-align: top; }
 td:first-child { width: 32%; }
 tr:nth-child(even) td { background: #eef3fb; }
 .status { font-weight: bold; color: ${statusColor}; }
 pre { background: #fff4f4; border: 1px solid #f0b4b4; padding: 10px; font-size: 10px; white-space: pre-wrap; }
 .footer { border-top: 1px solid #999; margin-top: 22px; padding-top: 8px; font-style: italic; font-size: 11px; }
</style></head><body>

<h1>RELEASE DETAILS REPORT</h1>
<div class="sub">Post-Build Summary</div>
<hr class="rule"/>

<h2>Build Overview</h2>
<table>
 <tr><th>Field</th><th>Value</th></tr>
 <tr><td>Project Name</td><td>${esc(projectName)}</td></tr>
 <tr><td>Service / Module</td><td>${esc(artifactId)} (Java / Maven)</td></tr>
 <tr><td>Version Built</td><td>${esc(versionText)}</td></tr>
 <tr><td>Environment</td><td>${esc(env.ENVIRONMENT)}</td></tr>
 <tr><td>Committed By</td><td>${esc(author)}${email ? ' &lt;' + esc(email) + '&gt;' : ''}</td></tr>
 <tr><td>Built On</td><td>${esc(builtOn)}</td></tr>
 <tr><td>Pipeline / Build</td><td>Jenkins Job: ${esc(env.JOB_NAME)} / Build #${env.BUILD_NUMBER}</td></tr>
 <tr><td>Commit SHA</td><td>${esc(sha)}</td></tr>
 <tr><td>Git Tag</td><td>${esc(gitTag)}</td></tr>
 <tr><td>Related Ticket</td><td>${esc(ticket)}</td></tr>
</table>

<h2>Change Summary</h2>
<p>${changeSummary ?: 'No commit message.'}</p>

<h2>Changed Files</h2>
<table>
 <tr><th>Change</th><th>File</th></tr>
 ${fileRows}
</table>

<h2>Build Details</h2>
<table>
 <tr><td>Build Result</td><td><span class="status">${status}</span></td></tr>
 <tr><td>Failed Stage</td><td>${ok ? '-' : esc(env.CURRENT_STAGE)}</td></tr>
 <tr><td>Jar Size</td><td>${ok && jarSize ? esc(jarSize) : '-'}</td></tr>
 <tr><td>Build Duration</td><td>${esc(currentBuild.durationString.replace(' and counting', ''))}</td></tr>
 <tr><td>Java Version</td><td>${esc(javaVer ?: 'n/a')}</td></tr>
 <tr><td>Deployment Strategy</td><td>${esc(env.DEPLOY_STRATEGY)}</td></tr>
 <tr><td>Health Check</td><td>${ok ? 'Passed (jar built and archived)' : 'Failed (no jar produced)'}</td></tr>
 <tr><td>Rollback Available</td><td>${esc(rollback)}</td></tr>
</table>
${errorText ? '<h2>Error Details</h2><pre>' + esc(errorText) + '</pre>' : ''}

<div class="footer">
 This report was automatically generated by the Jenkins pipeline after build #${env.BUILD_NUMBER}.
 For questions, contact the DevOps team or the committing engineer.<br/>
 Generated on: ${esc(builtOn)} | Report ID: ${esc(reportId)}
</div>
</body></html>"""

    writeFile file: 'build-report.html', text: html, encoding: 'UTF-8'

    def pdf = "build-report-${env.BUILD_NUMBER}.pdf"
    bat(returnStatus: true, script: """
        "%BROWSER%" --headless --disable-gpu --no-sandbox --no-pdf-header-footer ^
          --user-data-dir="%WORKSPACE%\\.chrome-profile" ^
          --print-to-pdf="%WORKSPACE%\\${pdf}" "%WORKSPACE%\\build-report.html"
        if not exist "%STATE_DIR%\\reports" mkdir "%STATE_DIR%\\reports"
        copy /Y "%WORKSPACE%\\${pdf}" "%STATE_DIR%\\reports\\" >nul
    """)

    // Shows the PDF (and jar) as downloadable links on the Jenkins build page
    archiveArtifacts artifacts: pdf, allowEmptyArchive: true
    if (ok && currentJar) {
        archiveArtifacts artifacts: "target/${currentJar}", allowEmptyArchive: true
        writeFile file: lastJarFile, text: "${currentJar}|${env.BUILD_NUMBER}"   // "previous jar" next time
    }
}
