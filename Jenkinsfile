pipeline {
    agent none
    tools {
        jdk "JDK11"
    }
    environment {
        AUTHOR = "Ammar Khaq Baasir"
        EMAIL = "ammarbaasir19@gmail.com"
        APP = credentials("ammar_rahasia")
    }
    triggers {
         cron("*/5 * * * *")
        // pollSCM("*/5 * * * *")
        // upstream(upstreamProjects: 'job1, job2', threshold: hudson.model.Result.SUCCESS)
    }
    options {
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
    }
    stages {
        stage("Build") {
            agent {
                node {
                    label "linux && java21"
                }
            }
            steps {
                script {
                    def data = [
                        "firstName": "Ammar",
                        "lastName": "Baasir"
                    ]
                    writeJSON(file: "data.json", json:data)
                }
                echo("Start Build")
                sh("./mvnw clean compile test-compile")
                echo("Finish Build")
                echo("App User : ${APP_USR}")
                echo("App Password : ${APP_PSW}")
                sh('echo "App Password : $APP_PSW" > "rahasia.txt"')
            }
        }
        stage("Test") {
            agent {
                node {
                    label "linux && java21"
                }
            }
            steps {
                echo("Author ${AUTHOR}")
                echo("Email ${EMAIL}")
                echo("Start Test")
                sh("./mvnw test")
                echo("Finish Test")
            }
        }
        stage("Deploy") {
            agent {
                node {
                    label "linux && java21"
                }
            }
            steps {
                echo("Hello Deploy 1")
                sleep(5)
                echo("Hello Deploy 2")
                echo("Hello Deploy 3")
            }
        }
    }
    post {
        always {
            echo "i will always says Hello Again"
        }
        success {
            echo "Yay,  I am Success"
        }
        failure {
            echo "Oh no, Failure"
        }
        cleanup {
            echo "Don't care success or error"
        }
    }
}