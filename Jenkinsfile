pipeline {
    agent any

    stages {
        stage('1. Verificar Herramientas') {
            steps {
                echo 'Iniciando pipeline de Tacomex...'
                sh 'java -version'
            }
        }

        stage('2. Compilar Order Service') {
            steps {
                echo 'Compilando microservicio order-service con Maven...'
                dir('order-service') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean compile'
                }
            }
        }

        stage('3. Ejecutar Pruebas') {
            steps {
                echo 'Ejecutando pruebas unitarias...'
                dir('order-service') {
                    sh './mvnw test'
                }
            }
        }
    }

    post {
        success {
            echo '¡ÉXITO! Todo el código de Tacomex compiló y pasó las pruebas.'
        }
        failure {
            echo 'ERROR: Algo falló en la compilación o en las pruebas.'
        }
    }
}
