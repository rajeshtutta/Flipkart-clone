pipeline {
    agent any

    tools {
        nodejs 'node18'
    }

    environment {
        REPO_URL = "https://github.com/rajeshtutta/Flipkart-clone.git"
        BRANCH = "main"
        ARTIFACT_NAME = "flipkart-backend-artifact"
    }

    stages {

        stage('Checkout Code') {
            steps {
                git branch: "${BRANCH}", url: "${REPO_URL}"
            }
        }

        stage('Check Project Structure') {
            steps {
                sh 'ls -R'
            }
        }

        stage('Install Backend Dependencies') {
            steps {
                dir('backend') {
                    sh 'npm install'
                }
            }
        }

        stage('Prepare Artifact') {
            steps {
                dir('backend') {
                    sh '''
                    rm -rf artifact
                    mkdir artifact

                    cp -r controllers routes *.js package.json db.js artifact/ || true
                    '''
                }
            }
        }

        stage('Create TAR Artifact') {
            steps {
                dir('backend') {
                    sh '''
                    tar -czvf ${ARTIFACT_NAME}.tar.gz artifact
                    '''
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                dir('backend') {
                    archiveArtifacts artifacts: "${ARTIFACT_NAME}.tar.gz", fingerprint: true
                }
            }
        }
    }

    post {
        success {
            echo "✅ Artifact created successfully"
        }
        failure {
            echo "❌ Build failed"
        }
    }
}
