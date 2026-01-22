pipeline {
    agent any // Specifies that the pipeline can run on any available agent.
    
    stages {
        
        stage('plan'){
            steps{
                echo "planning of the application"
            }
        }
        stage('Build') {
            steps {
                echo 'Building the application...' // Echo is a built-in Pipeline step.
                // Add your build commands here (e.g., 'sh "mvn clean install"').
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                // Add your test commands here (e.g., 'sh "mvn test"').
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to the environment...'
                // Add your deployment commands here.
            }
        }
    }
}
