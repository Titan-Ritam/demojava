pipeline {
    agent any

    environment {
        // Change this to your actual jar path if different
        JAR_FILE = 'target/demo-app.jar'
        // Your recipient email address
        RECIPIENT_EMAIL = 'your-email@example.com'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                // Change 'mvn clean package' to your build command (e.g. 'gradle build')
                sh 'mvn clean package | tee build.log'
            }
            post {
                always {
                    // Capture why it failed: pull ERROR lines from the log
                    sh '''
                        if [ -f build.log ]; then
                            grep -E "ERROR|BUILD FAILURE|Exception" build.log | head -50 > failure-reason.txt || echo "No obvious errors found" > failure-reason.txt
                        fi
                    '''
                }
            }
        }

        stage('Collect commit info') {
            steps {
                sh 'git log -1 --pretty=format:"Author: %an <%ae>%nCommit: %h%nMessage: %s%nDate: %ad" > commit-info.txt'
            }
        }

        stage('Compare jars') {
            steps {
                script {
                    sh '''
                        echo "=== JAR COMPARISON ===" > jar-comparison.txt
                        echo "-- Current jar --" >> jar-comparison.txt
                        ls -lh $JAR_FILE 2>/dev/null >> jar-comparison.txt
                        md5sum $JAR_FILE 2>/dev/null >> jar-comparison.txt
                        echo "-- Previous jar --" >> jar-comparison.txt
                        if [ -d previous-jar ] && [ -n "$(find previous-jar -name '*.jar')" ]; then
                            PREV_JAR=$(find previous-jar -name '*.jar' | head -1)
                            ls -lh "$PREV_JAR" >> jar-comparison.txt
                            md5sum "$PREV_JAR" >> jar-comparison.txt
                            if cmp -s "$PREV_JAR" "$JAR_FILE"; then
                                echo "Result: NO CHANGE (identical jars)" >> jar-comparison.txt
                            else
                                echo "Result: JARS DIFFER" >> jar-comparison.txt
                            fi
                        else
                            echo "No previous jar available (first build?)" >> jar-comparison.txt
                        fi
                    '''
                }
            }
        }
    }

    post {
        always {
            script {
                def commitInfo = readFile('commit-info.txt').trim()
                def jarComp = readFile('jar-comparison.txt').trim()
                def status = currentBuild.currentResult

                def body = """
Build Result: ${status}
Job: ${env.JOB_NAME} #${env.BUILD_NUMBER}
URL: ${env.BUILD_URL}

============ COMMIT INFO ============
${commitInfo}

============ JAR COMPARISON ============
${jarComp}
"""

                if (status == 'FAILURE') {
                    def failReason = readFile('failure-reason.txt').trim()
                    body += "\n\n========= WHY IT FAILED =========\n${failReason}"
                }

                emailext(
                    subject: "${status}: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    body: body,
                    to: "${env.RECIPIENT_EMAIL}",
                    attachLog: (status == 'FAILURE')
                )
            }
        }

        success {
            archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
    }
}