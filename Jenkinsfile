pipeline {
    agent any

    environment {
        IMAGE = 'fatmachelbi/backend-app:latest'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Fchelbi/spring-boot-devops.git'
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t backend-app:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag backend-app:latest $IMAGE
                        docker push $IMAGE
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create devops-net || true
                    docker start mysql || docker run -d --name mysql --network devops-net -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db mysql:8.0
                '''
                timeout(time: 2, unit: 'MINUTES') {
                    sh 'until docker exec mysql mysqladmin ping -h 127.0.0.1 -uroot -proot --silent; do sleep 5; done'
                }
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true
                    docker pull $IMAGE
                    docker run -d --name backend-app --network devops-net -p 8089:8080 -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" $IMAGE
                '''
            }
        }

        stage('Vérification avec logs') {
            steps {
                sh '''
                    sleep 30
                    docker ps
                    docker logs backend-app
                '''
            }
        }
    }
}
