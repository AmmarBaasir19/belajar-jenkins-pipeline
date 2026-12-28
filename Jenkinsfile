pipeline {
    agent {
        node {
            label "linux && java21"
        }
    }
    tools {
        jdk "JDK11"
    }
    stages {
        stage("Build") {
            steps {
                script {
                    def data = [
                        "firstName": "Ammar",
                        "lastName": "Baasir"
                    ]
                    writeJSON(file: "data.json", json:data)
                    }
                }
                echo("Start Build")
                sh("./mvnw clean compile test-compile")
                echo("Finish Build")
            }
        }
        stage("Test") {
            steps {
                echo("Start Test")
                sh("./mvnw test")
                echo("Finish Test")
            }
        }
        stage("Deploy") {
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