pipeline {
agent any

environment {
SCANNER_HOME = tool 'SonarScanner'
}

stages {
stage('Checkout Code') {
steps {
sh 'ls -la'
}
}

stage('SonarQube Analysis') {
steps {
withSonarQubeEnv('SonarQube') {
sh '''
${SCANNER_HOME}/bin/sonar-scanner \
-Dsonar.projectKey=sonar-lab-project \
-Dsonar.projectName=sonar-lab-project \
-Dsonar.sources=src
'''
}
}
}

stage('Verify Quality Gate') {
steps {
withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
sh '''
sleep 5
curl -s -u ${SONAR_TOKEN}: "http://localhost:9000/api/qualitygates/project_status?projectKey=sonar-lab-project" | python3 -m json.tool
'''
}
}
}
}
}
