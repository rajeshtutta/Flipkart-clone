pipeline {
    agent any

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

        stage('Verify Project Structure') {
            steps {
                sh '''
                echo "Listing repository structure..."
                ls -R
                '''
            }
        }

        stage('Install Backend Dependencies') {
            steps {
                dir('Flipkart-clone/flipkart-auth/backend') {
                    sh '''
                    echo "Installing Node.js dependencies..."
                    npm install
                    '''
                }
            }
        }

        stage('Prepare Artifact Directory') {
            steps {
                dir('Flipkart-clone/flipkart-auth/backend') {
                    sh '''
                    echo "Creating artifact folder..."

                    rm -rf artifact
                    mkdir -p artifact

                    # Copy backend source code only
                    cp -r controllers routes *.js package.json db.js artifact/ || true

                    echo "Files copied to artifact folder"
                    '''
                }
            }
        }

        stage('Create TAR Artifact') {
            steps {
                dir('Flipkart-clone/flipkart-auth/backend') {
                    sh '''
                    tar -czvf ${ARTIFACT_NAME}.tar.gz artifact
                    echo "Artifact created successfully"
                    '''
                }
            }
        }

        stage('Archive Artifact in Jenkins') {
            steps {
                dir('Flipkart-clone/flipkart-auth/backend') {
                    archiveArtifacts artifacts: "${ARTIFACT_NAME}.tar.gz", fingerprint: true
                }
            }
        }
    }

    post {
        success {
            echo "✅ Artifact build completed successfully!"
        }
        failure {
            echo "❌ Build failed. Check logs!"
        }
    }
}
