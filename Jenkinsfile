pipeline {
    agent none
    tools {
        jdk "JDK11"
    }
    environment {
        AUTHOR = "Ammar Khaq Baasir"
        EMAIL = "ammarbaasir19@gmail.com"
    }
    stages {
        stage("Prepare") {
            environment {
                APP = credentials("ammar_rahasia")
            }
            agent {
                node {
                    label "linux && java21"
                }
            }
            steps {
                echo("App User : ${APP_USR}")
                echo("App Password : ${APP_PSW}")
            }
        }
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