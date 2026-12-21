pipeline {
    agent any
    tools { maven 'Maven3'; jdk 'JDK17' }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Deploy to CloudHub') {
            steps {
                withCredentials([
                    file(credentialsId: 'bank-dev-config', variable: 'APP_CONFIG'),
                    string(credentialsId: 'anypoint-client-id',     variable: 'ANYPOINT_ID'),
                    string(credentialsId: 'anypoint-client-secret', variable: 'ANYPOINT_SECRET'),
                    string(credentialsId: 'dev-business-group-id',  variable: 'BG_ID'),
                    string(credentialsId: 'dev-env-name',           variable: 'ENV_NAME')
                ]) {
                    bat '''
                        if not exist src\\main\\resources mkdir src\\main\\resources
                        copy /Y "%APP_CONFIG%" src\\main\\resources\\dev-config.yaml
                        mvn -B clean package mule:deploy -DmuleDeploy ^
                            "-Danypoint.client.id=%ANYPOINT_ID%" ^
                            "-Danypoint.client.secret=%ANYPOINT_SECRET%" ^
                            "-Dbusiness.group.id=%BG_ID%" ^
                            "-Denv=%ENV_NAME%" ^
                            -Ddeployment.region=ap-southeast-1 ^
                            -Ddeployment.workers=1 ^
                            -Ddeployment.workerType=MICRO
                    '''
                }
            }
        }
    }
    post { always { cleanWs() } }
}