
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'mohamedhmza123/comingsoon-page:latest'
    }

    stages {

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/mohamedhmza123/my-project.git'
            }
        }

        stage('Build Image') {
            steps {
                sh '''
                    docker build -t $DOCKER_IMAGE .
                '''
            }
        }

        stage('Push Image') {
            steps {
                sh '''
                    docker push $DOCKER_IMAGE
                '''
            }
        }

        stage('Test Ansible') {
            steps {
                sh '''
                    ansible-playbook -i inventory \
                    ansible-playbook.yml --syntax-check
                '''
            }
        }

        stage('Deploy to Two Hosts') {
            steps {
                sh '''
                    ansible-playbook -i inventory \
                    ansible-playbook.yml
                '''
            }
        }
    }

    post {
        success {
            echo 'Successfully deployed to both hosts!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }

        always {
            sh 'docker logout || true'
        }
    }
}

