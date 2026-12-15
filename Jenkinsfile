pipeline {
    agent any

    environment {
        IMAGE     = "sampleapp:${env.BUILD_NUMBER}"
        CONTAINER = 'samplerunning'
        STAGING   = 'http://172.16.0.10:5050/'
        PROD_SSH  = 'deploy@192.0.2.10'
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE .'
            }
        }

        stage('Deploy to staging') {
            steps {
                sh '''
                    docker rm -f $CONTAINER || true
                    docker run -d --name $CONTAINER --restart unless-stopped -p 5050:5050 $IMAGE
                '''
            }
        }

        stage('Test staging') {
            steps {
                sh '''
                    for i in $(seq 1 15); do
                        curl -sf $STAGING > /dev/null && break
                        sleep 2
                    done
                    curl -sf $STAGING | grep "You are calling me from"
                '''
            }
        }

        stage('Deploy to production') {
            steps {
                sshagent(credentials: ['dmz010-deploy']) {
                    sh '''
                        SSH="ssh -o StrictHostKeyChecking=accept-new $PROD_SSH"
                        docker save $IMAGE | $SSH docker load
                        $SSH "docker rm -f $CONTAINER || true"
                        $SSH docker run -d --name $CONTAINER --restart unless-stopped -p 127.0.0.1:5050:5050 $IMAGE
                    '''
                }
            }
        }

        stage('Test production') {
            steps {
                sshagent(credentials: ['dmz010-deploy']) {
                    sh '''
                        for i in $(seq 1 15); do
                            ssh $PROD_SSH curl -sf http://127.0.0.1:5050/ > /dev/null && break
                            sleep 2
                        done
                        curl -skf https://192.0.2.10/ | grep "You are calling me from"
                    '''
                }
            }
        }
    }
}