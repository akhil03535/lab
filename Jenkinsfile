node {
    
    stage('Checkout Code') {
        echo "Cloning ORS repository from GitHub..."
        git url: 'https://github.com/akhil03535/lab.git', branch: 'main'
    }

    stage('Setup Environment') {
        echo "Setting up environment..."
        
        sh 'mvn --version'
    }

    stage('Build') {
        echo "Starting build process..."
        sh 'mvn clean install -DskipTests'
    }

    stage('Run Tests') {
        echo "Running test cases..."
        sh 'mvn test'
    }

    stage('Archive Artifacts') {
        echo "Archiving build output..."
        archiveArtifacts artifacts: 'target/*.jar', followSymlinks: false
    }

    stage('Post Build') {
        echo "Pipeline execution completed successfully!"
    }
}
