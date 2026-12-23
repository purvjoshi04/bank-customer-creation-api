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
                    string(credentialsId: 'anypoint-username',     variable: 'ANYPOINT_USER'),
                    string(credentialsId: 'anypoint-password',     variable: 'ANYPOINT_PASS'),
                    string(credentialsId: 'dev-business-group-id', variable: 'BG_ID'),
                    string(credentialsId: 'dev-env-name',          variable: 'ENV_NAME')
                ]) {
                    bat '''
                        if not exist src\\main\\resources mkdir src\\main\\resources
                        copy /Y "%APP_CONFIG%" src\\main\\resources\\dev-config.yaml
                        mvn -B -s ci-settings.xml clean deploy ^
                            "-Danypoint.username=%ANYPOINT_USER%" ^
                            "-Danypoint.password=%ANYPOINT_PASS%" ^
                            "-Dbusiness.group.id=%BG_ID%" ^
                            "-Denv=%ENV_NAME%" ^
                            "-Ddeployment.target=Cloudhub-US-East-2"
                        if errorlevel 1 exit /b 1
                        mvn -B -s ci-settings.xml mule:deploy -DmuleDeploy ^
                            "-Danypoint.username=%ANYPOINT_USER%" ^
                            "-Danypoint.password=%ANYPOINT_PASS%" ^
                            "-Dbusiness.group.id=%BG_ID%" ^
                            "-Denv=%ENV_NAME%" ^
                            "-Ddeployment.target=Cloudhub-US-East-2"
                    '''
                }
            }
        }
    }
    post { always { cleanWs() } }
}