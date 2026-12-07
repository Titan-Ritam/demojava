// Jenkinsfile - builds the project and creates a PDF build report after EVERY build
// (success or failure). Works on Jenkins running on Windows, with no extra plugins.
// The PDF is made with Microsoft Edge in headless mode, which ships with Windows 10/11.

pipeline {
    agent any

    // Optional: if you configured Maven/JDK under "Manage Jenkins > Tools",
    // uncomment and use the names you gave them there.
    // tools { maven 'Maven3'; jdk 'JDK17' }

    environment {
        // Folder OUTSIDE the workspace that remembers the last good jar between builds
        STATE_DIR = "C:\\jenkins-state\\${JOB_NAME}"
        EDGE      = "C:\\Program Files (x86)\\Microsoft\\Edge\\Application\\msedge.exe"
    }

    stages {
        stage('Checkout') {
            steps {
                script { env.CURRENT_STAGE = 'Checkout' }
                checkout scm
            }
        }

        stage('Build') {
            steps {
                script {
                    env.CURRENT_STAGE = 'Build'
                    // Save the Maven output to build.log so the report can quote the error
                    def rc = bat(returnStatus: true, script: 'call mvn -B clean package > build.log 2>&1')   // "call" is required: mvn is a .cmd file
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
                // Needs the "Email Extension" plugin + SMTP set up in Manage Jenkins > System.
                emailext(
                    to: 'mondalritam038@gmail.com',
                    subject: "[${currentBuild.currentResult}] ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    mimeType: 'text/html',
                    body: """<p>Build <b>${env.JOB_NAME} #${env.BUILD_NUMBER}</b> finished with status
                             <b>${currentBuild.currentResult}</b>.</p>
                             <p>The full report is attached as a PDF.</p>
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

def generateReport() {
    def status = currentBuild.currentResult          // SUCCESS / FAILURE / UNSTABLE ...

    bat '@if not exist "%STATE_DIR%" mkdir "%STATE_DIR%"'

    // 1. Who made the last commit
    def author = 'n/a', email = 'n/a', hash = 'n/a', message = 'n/a', date = 'n/a'
    def gitOut = bat(returnStdout: true,
        script: '@git log -1 --pretty=format:"%%an|%%ae|%%h|%%ci|%%s" 2>nul & exit /b 0').trim()
    if (gitOut) {
        def p = gitOut.split('\\|', 5)
        author = p[0]; email = p[1]; hash = p[2]; date = p[3]; message = p.length > 4 ? p[4] : ''
    }

    // 2. Previous jar (remembered from the last successful build)
    def lastJarFile = "${env.STATE_DIR}\\last-jar.txt"
    def previousJar = fileExists(lastJarFile) ? readFile(lastJarFile).trim() : 'None (first successful build)'

    // 3. Current jar (Maven puts it in target\)
    def jars = bat(returnStdout: true, script: '@dir /b target\\*.jar 2>nul & exit /b 0')
        .trim().readLines().findAll { it && !it.startsWith('original-') && !it.contains('-sources') }
    def currentJar = jars ? jars[0].trim() : 'Not produced (build did not create a jar)'

    // 4. Error details if the build failed
    def errorText = ''
    if (status != 'SUCCESS') {
        if (fileExists('build.log')) {
            def lines = readFile('build.log').readLines()
            def errs = lines.findAll { it.contains('[ERROR]') }
            errorText = (errs ? errs.take(40) : lines.takeRight(40)).join('\n')
        } else {
            errorText = "Build failed in stage '${env.CURRENT_STAGE}' before Maven ran. See the Jenkins console log."
        }
    }

    def color = status == 'SUCCESS' ? '#1a7f37' : '#cf222e'
    def html = """<!DOCTYPE html>
<html><head><meta charset="UTF-8"><style>
 body{font-family:Segoe UI,Arial,sans-serif;margin:32px;color:#222}
 h1{margin:0 0 4px} .status{color:${color};font-weight:bold;font-size:20px}
 table{border-collapse:collapse;width:100%;margin-top:16px}
 td{border:1px solid #ccc;padding:8px;vertical-align:top} td:first-child{width:30%;background:#f5f5f5;font-weight:bold}
 pre{background:#fff4f4;border:1px solid #f0b4b4;padding:12px;font-size:11px;white-space:pre-wrap}
</style></head><body>
<h1>Build Report - ${esc(env.JOB_NAME)} #${env.BUILD_NUMBER}</h1>
<div class="status">Status: ${status}</div>
<table>
 <tr><td>Build started</td><td>${esc(new Date(currentBuild.startTimeInMillis).toString())}</td></tr>
 <tr><td>Duration</td><td>${esc(currentBuild.durationString)}</td></tr>
 <tr><td>Last commit by</td><td>${esc(author)} &lt;${esc(email)}&gt;</td></tr>
 <tr><td>Commit</td><td>${esc(hash)} - ${esc(message)}<br/>${esc(date)}</td></tr>
 <tr><td>Previous jar</td><td>${esc(previousJar)}</td></tr>
 <tr><td>Current jar</td><td>${esc(currentJar)}</td></tr>
 <tr><td>Failed stage</td><td>${status == 'SUCCESS' ? '-' : esc(env.CURRENT_STAGE)}</td></tr>
 <tr><td>Build URL</td><td>${esc(env.BUILD_URL)}</td></tr>
</table>
${errorText ? '<h3>Error details</h3><pre>' + esc(errorText) + '</pre>' : ''}
</body></html>"""

    writeFile file: 'build-report.html', text: html, encoding: 'UTF-8'

    def pdf = "build-report-${env.BUILD_NUMBER}.pdf"
    bat(returnStatus: true, script: """
        if not exist "%EDGE%" set "EDGE=C:\\Program Files\\Microsoft\\Edge\\Application\\msedge.exe"
        "%EDGE%" --headless --disable-gpu --no-pdf-header-footer ^
          --user-data-dir="%WORKSPACE%\\.edge-profile" ^
          --print-to-pdf="%WORKSPACE%\\${pdf}" "%WORKSPACE%\\build-report.html"
        if not exist "%STATE_DIR%\\reports" mkdir "%STATE_DIR%\\reports"
        copy /Y "%WORKSPACE%\\${pdf}" "%STATE_DIR%\\reports\\" >nul
    """)

    // Shows the PDF (and jar) as downloadable links on the Jenkins build page
    archiveArtifacts artifacts: pdf, allowEmptyArchive: true
    if (status == 'SUCCESS' && jars) {
        archiveArtifacts artifacts: "target/${currentJar}", allowEmptyArchive: true
        writeFile file: lastJarFile, text: currentJar     // becomes "previous jar" next time
    }
}
