pipeline {
    agent {
        node {
            label "linux && java21"
        }
    }
    stages {
        stage("Build") {
            steps {
                echo("Hello Build")
            }
        }
        stage("Test") {
            steps {
                echo("Hello Test")
                sh("Error")
            }
        }
        stage("Deploy") {
            steps {
                echo("Hello Deploy")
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