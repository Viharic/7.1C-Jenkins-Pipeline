pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building the code using Maven to compile and package the application'
                echo 'Tool: Maven'
            }
        }
        stage('Unit and Integration Tests') {
            steps {
                echo 'Running unit tests using JUnit'
                echo 'Running integration tests using Selenium'
            }
        }
        stage('Code Analysis') {
            steps {
                echo 'Analysing code with SonarQube to ensure industry standards are met'
            }
        }
        stage('Security Scan') {
            steps {
                echo 'Performing security scan using OWASP Dependency-Check'
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Deploying application to staging environment on AWS EC2'
            }
        }
        stage('Integration Tests on Staging') {
            steps {
                echo 'Running integration tests on staging environment using Selenium'
            }
        }
        stage('Deploy to Production') {
            steps {
                echo 'Deploying application to production environment on AWS EC2'
            }
        }
    }
}
