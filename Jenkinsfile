pipeline {
    agent any

    stages {
        stage('Build') {
            stages {
                stage('Compile') {
                    steps {
                        echo 'Compiling...'
                        sleep 1
                    }
                }
                stage('Package') {
                    steps {
                        echo 'Packaging...'
                        sleep 1
                    }
                }
            }
        }

        stage('Registering build artifact') {
            steps {
                withEnv(["MY_ENV=VALUE"]){
                registerBuildArtifactMetadata(
                    name: "artifact-prod-test-1",
                    version: "1.0.0",
                    type: "docker",
                    url: "http://your-url-here.com",
                    digest: "6f637064707039346163663237383938",
                    label: "prod"
                )
            }
        }
        }

        stage('Test') {
            steps {
                echo 'Running Unit Tests...'
                sleep 1
                echo 'Running Integration Tests...'
                sleep 1
            }
        }

    }
}
