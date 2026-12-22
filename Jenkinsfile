pipeline {
    agent any

    tools {
        jdk 'jdk21'
        maven 'maven'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        COMPOSE_FILE = 'deploy/docker-compose.yml'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Start test dependencies') {
            steps {
                bat 'docker compose -f %COMPOSE_FILE% up -d --wait mysql consul'
            }
        }

        stage('Build and test all services') {
            steps {
                withEnv([
                    'SPRING_DATASOURCE_URL=jdbc:mysql://127.0.0.1:3307/carservicedb?createDatabaseIfNotExist=true',
                    'SPRING_DATASOURCE_USERNAME=root',
                    'SPRING_DATASOURCE_PASSWORD=lab32_local_password',
                    'SPRING_CLOUD_CONSUL_HOST=localhost',
                    'SPRING_CLOUD_CONSUL_PORT=8500'
                ]) {
                    bat 'mvn -B -f car/pom.xml clean verify'
                }
                withEnv([
                    'SPRING_DATASOURCE_URL=jdbc:mysql://127.0.0.1:3307/clientservicedb?createDatabaseIfNotExist=true',
                    'SPRING_DATASOURCE_USERNAME=root',
                    'SPRING_DATASOURCE_PASSWORD=lab32_local_password',
                    'SPRING_CLOUD_CONSUL_HOST=localhost',
                    'SPRING_CLOUD_CONSUL_PORT=8500'
                ]) {
                    bat 'mvn -B -f client/pom.xml clean verify'
                }
                bat 'mvn -B -f gateway/pom.xml clean verify'
                bat 'mvn -B -f server_eureka/pom.xml clean verify'
            }
        }

        stage('SonarQube analyses') {
            parallel {
                stage('SonarQube - car') {
                    steps {
                        ws("${env.WORKSPACE}@sonar-car") {
                            checkout scm
                            withSonarQubeEnv('SonarQube-Car') {
                                bat 'mvn -B -f car/pom.xml org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=car -Dsonar.projectName=car'
                            }
                            timeout(time: 10, unit: 'MINUTES') {
                                waitForQualityGate abortPipeline: true
                            }
                        }
                    }
                }
                stage('SonarQube - client') {
                    steps {
                        ws("${env.WORKSPACE}@sonar-client") {
                            checkout scm
                            withSonarQubeEnv('SonarQube-Client') {
                                bat 'mvn -B -f client/pom.xml org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=client -Dsonar.projectName=client'
                            }
                            timeout(time: 10, unit: 'MINUTES') {
                                waitForQualityGate abortPipeline: true
                            }
                        }
                    }
                }
            }
        }

        stage('Build and deploy with Docker Compose') {
            steps {
                bat 'docker compose -f %COMPOSE_FILE% up -d --build'
                bat 'docker compose -f %COMPOSE_FILE% ps'
            }
        }
    }

    post {
        always {
            script {
                bat(returnStatus: true, script: 'docker compose -f %COMPOSE_FILE% ps')
            }
        }
        success {
            echo 'Les quatre services sont construits et le déploiement Compose a été demandé.'
        }
    }
}
