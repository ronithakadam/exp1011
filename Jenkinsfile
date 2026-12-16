pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
    steps {
        echo "Verifying Python syntax..."

        bat '"C:\Users\STUDENT\AppData\Local\Programs\Python\Python315\python.exe" -m py_compile app.py'
    }
}

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Building image tagged with Build #${env.BUILD_NUMBER} and latest..."

                bat '"C:\Program Files\Docker\Docker\resources\bin\docker" build -t localhost:5000/student-demo-app:%BUILD_NUMBER% -t localhost:5000/student-demo-app:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing versioned and latest tags to local registry..."

               bat '"C:\Program Files\Docker\Docker\resources\bin\docker" push localhost:5000/student-demo-app:%BUILD_NUMBER%'
               bat '"C:\Program Files\Docker\Docker\resources\bin\docker" push localhost:5000/student-demo-app:latest'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }
    }
}
