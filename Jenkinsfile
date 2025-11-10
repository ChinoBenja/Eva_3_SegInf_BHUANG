pipeline {
    // Usamos un agente de Docker con Python para que Bandit funcione
    agent { docker { image 'python:3.9-slim' } } 

    stages {
        // Actividad 1: Etapa 1
        stage('Build') {
            steps {
                echo 'Construyendo el proyecto...'
            }
        }
        
        // Actividad 1: Etapa 2
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas...'
            }
        }
        
        // Actividad 2: Etapa 3 (DevSecOps)
        stage('Security Scan') {
            steps {
                echo 'Instalando herramientas de seguridad...'
                // Instala las dependencias y la herramienta bandit [cite: 78]
                sh 'pip install -r requirements.txt' 
                
                echo 'Ejecutando análisis estático con Bandit...'
                // Ejecuta bandit. '|| true' es importante para que el pipeline no falle. [cite: 83]
                sh 'bandit -r . || true' 
            }
        }
    }
}