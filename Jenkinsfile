pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/seu-repo/devflow.git'
            }
        }

        stage('Apply Kaniko Job') {
            steps {
                sh 'kubectl delete job kaniko-build -n apps || true'
                sh 'kubectl apply -f k8s/apps/kaniko-job.yaml'
            }
        }

        stage('Wait Build') {
            steps {
                sh 'kubectl wait --for=condition=complete job/kaniko-build -n apps --timeout=120s'
            }
        }

        stage('Deploy App') {
            steps {
                sh 'kubectl apply -f k8s/apps/'
            }
        }
    }
}