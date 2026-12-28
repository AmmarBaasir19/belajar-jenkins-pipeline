pipeline {
    agent {
        node {
            label "linux && java21"
        }
    }
    stages {
        stage("Hello") {
            steps {
                echo("Hello Pipeline")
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