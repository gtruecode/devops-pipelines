pipeline {
    agent any

    stages {

        stage('Clone Repo A') {
            steps {
                // Replace YOUR_USERNAME with your GitHub username
                git url: 'https://github.com/gtruecode/grpc.git', branch: 'master'
            }
        }

        stage('Generate Doxygen Config') {
            steps {
                sh 'doxygen -g doxygen.cfg'
            }
        }

        stage('Adjust Doxygen Config') {
            steps {
                sh '''
                    # Set INPUT to the src folder
                    sed -i 's|^INPUT .*|INPUT = src|' doxygen.cfg

                    # Disable all outputs except HTML
                    sed -i 's/^GENERATE_LATEX.*/GENERATE_LATEX = NO/' doxygen.cfg
                    sed -i 's/^GENERATE_RTF.*/GENERATE_RTF   = NO/' doxygen.cfg
                    sed -i 's/^GENERATE_XML.*/GENERATE_XML   = NO/' doxygen.cfg
                    sed -i 's/^GENERATE_MAN.*/GENERATE_MAN   = NO/' doxygen.cfg
                    sed -i 's/^GENERATE_HTML.*/GENERATE_HTML  = YES/' doxygen.cfg
                '''
            }
        }

        stage('Run Doxygen') {
            steps {
                sh 'doxygen doxygen.cfg'
            }
        }

        stage('Pack Output') {
            steps {
                sh 'tar -czf doc.tar.gz html/'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'doc.tar.gz', fingerprint: true
            }
        }
    }
}