pipeline {
    agent any
    environment {
        IMAGE_NAME = "natwar74/jenkins-cicd-app"
        IMAGE_TAG  = "${BUILD_NUMBER}"
        DOCKERHUB  = credentials('dockerhub-creds')
        CONTAINER  = "jenkins-cicd-app"
    }
    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }
    triggers { pollSCM('H/2 * * * *') }
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Install') {
            steps {
                sh '''
                python3 -m venv venv
                venv/bin/pip install --upgrade pip
                venv/bin/pip install -r requirements.txt pytest flake8
                '''
            }
        }
        stage('Lint') {
            steps { sh 'venv/bin/flake8 app.py test_app.py --max-line-length=100' }
        }
        stage('Test') {
            steps { sh 'venv/bin/pytest -v --junitxml=test-results.xml' }
        }
        stage('Docker Build') {
            steps { sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG -t $IMAGE_NAME:latest .' }
        }
        stage('Push to Docker Hub') {
            steps {
                sh '''
                echo "$DOCKERHUB_PSW" | docker login -u "$DOCKERHUB_USR" --password-stdin
                docker push $IMAGE_NAME:$IMAGE_TAG
                docker push $IMAGE_NAME:latest
                '''
            }
        }
        stage('Deploy + Health Check') {
            steps {
                sh '''
                PREV=$(docker inspect -f '{{.Config.Image}}' $CONTAINER 2>/dev/null || true)
                docker rm -f $CONTAINER 2>/dev/null || true
                docker run -d --name $CONTAINER -p 5050:5000 --restart unless-stopped $IMAGE_NAME:$IMAGE_TAG
                for i in 1 2 3 4 5 6; do
                    if curl -fs http://localhost:5050/health > /dev/null; then echo "App healthy"; exit 0; fi
                    sleep 3
                done
                echo "Health check FAIL - rollback"
                docker rm -f $CONTAINER
                if [ -n "$PREV" ]; then
                    docker run -d --name $CONTAINER -p 5050:5000 --restart unless-stopped $PREV
                fi
                exit 1
                '''
            }
        }
    }
    post {
        always {
            junit allowEmptyResults: true, testResults: 'test-results.xml'
            sh 'docker logout || true'
            sh 'docker image prune -f || true'
        }
    }
}
