pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'ramreddy80/jenkins-java-app'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
    }

    stages {

        // Stage 1: Checkout source code
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Ramreddy80/sonar.git'
            }
        }

        // Stage 2: Build Java application
        stage('Build Application') {
            steps {
                bat 'mvn clean package'
            }
        }

        // Stage 3: SonarQube analysis
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    bat 'mvn sonar:sonar'
                }
            }
        }

        // Stage 4: Build Docker image
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build(
                        "${DOCKER_IMAGE}:${BUILD_NUMBER}"
                    )
                }
            }
        }

        // Stage 5: Push Docker image
        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry(
                        'https://index.docker.io/v1/',
                        DOCKER_CREDENTIALS
                    ) {
                        docker.image(
                            "${DOCKER_IMAGE}:${BUILD_NUMBER}"
                        ).push()

                        docker.image(
                            "${DOCKER_IMAGE}:${BUILD_NUMBER}"
                        ).push('latest')
                    }
                }
            }
        }
    }

    // Post build actions
    post {
        success {
            echo '================================'
            echo 'BUILD SUCCESSFUL!'
            echo 'Docker image pushed successfully!'
            echo '================================'
        }

        failure {
            echo '================================'
            echo 'BUILD FAILED!'
            echo 'Please check Jenkins console output.'
            echo '================================'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
