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
                    file(credentialsId: 'bank-dev-config',   variable: 'APP_CONFIG'),
                    file(credentialsId: 'bank-dev-settings', variable: 'MVN_SETTINGS'),
                    string(credentialsId: 'anypoint-client-id',     variable: 'ANYPOINT_ID'),
                    string(credentialsId: 'anypoint-client-secret', variable: 'ANYPOINT_SECRET')
                ]) {
                    bat '''
                        if not exist src\\main\\resources mkdir src\\main\\resources
                        copy /Y "%APP_CONFIG%" src\\main\\resources\\dev-config.yaml
                        mvn -B -s "%MVN_SETTINGS%" clean package mule:deploy -DmuleDeploy ^
                            "-Danypoint.client.id=%ANYPOINT_ID%" ^
                            "-Danypoint.client.secret=%ANYPOINT_SECRET%" ^
                            -Denv=Sandbox ^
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