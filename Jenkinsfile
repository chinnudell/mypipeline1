
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                // Old repo నుండి code pull అవుతుంది
                git branch: 'main', url: 'https://github.com/<your-username>/<your-old-repo>.git'
            }
        }

        stage('Build') {
            steps {
                echo "🚀 Build Stage Running..."
                sh 'ls -l'  // ఫైళ్లు list చేస్తుంది
            }
        }

        stage('Test') {
            steps {
                echo "🧪 Running Tests..."
                // ఇక్కడ మీ test commands పెట్టవచ్చు
            }
        }

        stage('Deploy') {
            steps {
                echo "📦 Deploying Application..."
                // future లో deploy commands పెట్టవచ్చు
            }
        }
    }
}
