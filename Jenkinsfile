
pipeline {
    agent any

    environment {
        JAR_FILE = 'target/demo-app.jar'
        RECIPIENT_EMAIL = 'mondalritam038@gmail.com'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                script {
                    bat '''
                        where mvn >nul 2>&1
                        if errorlevel 1 (
                            echo ERROR: Maven is not installed or not in PATH
                            exit /b 1
                        )

                        mvn clean package > build.log 2>&1
                        if errorlevel 1 (
                            echo Maven build failed!
                            exit /b 1
                        )
                    '''
                }
            }
        }

        stage('Collect failure reason') {
            steps {
                script {
                    bat '''
                        if exist build.log (
                            findstr /C:"ERROR" /C:"BUILD FAILURE" /C:"Exception" build.log > failure-reason.txt
                            if errorlevel 1 (
                                echo No errors found in build log > failure-reason.txt
                            )
                        ) else (
                            echo No build log found > failure-reason.txt
                        )
                    '''
                }
            }
        }

        stage('Collect commit info') {
            steps {
                script {
                    bat '''
                        git log -1 --pretty=format:"Author: %%an ^<%%ae^>^nCommit: %%h^nMessage: %%s" > commit-info.txt
                    '''
                }
            }
        }

        stage('Compare jars') {
            steps {
                script {
                    bat '''
                        echo === JAR COMPARISON === > jar-comparison.txt

                        echo -- Current jar -- >> jar-comparison.txt

                        if exist target/demo-app.jar (
                            dir target/demo-app.jar >> jar-comparison.txt
                        ) else (
                            echo Current jar not found >> jar-comparison.txt
                        )

                        echo -- Previous jar -- >> jar-comparison.txt

                        if exist previous-jar/*.jar (
                            for %%f in (previous-jar/*.jar) do (
                                echo %%f >> jar-comparison.txt

                                if exist target/demo-app.jar (
                                    fc /b "target/demo-app.jar" "%%f" > nul
                                    if errorlevel 1 (
                                        echo Result: JARS DIFFER >> jar-comparison.txt
                                    ) else (
                                        echo Result: NO CHANGE >> jar-comparison.txt
                                    )
                                )
                            )
                        ) else (
                            echo No previous jar available >> jar-comparison.txt
                        )
                    '''
                }
            }
        }
    }

    post {
        always {
            script {
                def commitInfo = 'No commit info available'
                def jarComp = 'No jar comparison available'
                def failReason = 'No failure reason available'

                try {
                    commitInfo = readFile('commit-info.txt').trim()
                } catch (Exception e) {
                    echo "Could not read commit info"
                }

                try {
                    jarComp = readFile('jar-comparison.txt').trim()
                } catch (Exception e) {
                    echo "Could not read jar comparison"
                }

                try {
                    failReason = readFile('failure-reason.txt').trim()
                } catch (Exception e) {
                    echo "Could not read failure reason"
                }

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
                    body += """
============ WHY IT FAILED ============
${failReason}
"""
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
