
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "omshankar2002/java-webapp"
        CONTAINER_NAME = "java-webapp"
        APP_PORT = "8080"
        DOCKER_CREDENTIALS = "dockerhub-credentials"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        
	stage('Maven Build') {
    	   steps {
        	dir('hello-world') {
            	echo 'Building Java application...'
            	sh 'mvn clean package -DskipTests'
        	}
   	  }
	}

	stage('Docker Build') {
    	    steps {
        	dir('hello-world') {
            	echo 'Building Docker image...'
            	sh 'docker build -t $DOCKER_IMAGE:$BUILD_NUMBER .'
            	sh 'docker tag $DOCKER_IMAGE:$BUILD_NUMBER $DOCKER_IMAGE:latest'
        	}
    	  }
	}


        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $DOCKER_IMAGE:$BUILD_NUMBER
                        docker push $DOCKER_IMAGE:latest
                        docker logout
                    '''
                }
            }
        }

        
stage('Deploy') {
    steps {
        sshagent(credentials: ['docker-host-ssh-key']) {
            sh '''
                ssh -o StrictHostKeyChecking=no ubuntu@15.207.222.186 "
                    docker pull omshankar2002/java-webapp:latest &&
                    docker rm -f java-webapp || true
                "

                ssh -o StrictHostKeyChecking=no ubuntu@15.207.222.186 "
                    docker run -d \
                    --name java-webapp \
                    --restart unless-stopped \
                    -p 8080:8080 \
                    omshankar2002/java-webapp:latest
                "
            '''
        }
    }
}


    post {
        success {
            echo 'Application deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}

