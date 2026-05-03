pipeline {
    agent any

    stages {

        stage('Clone Repo A') {
            steps {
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
                    sed -i 's|^INPUT .*|INPUT = src|' doxygen.cfg
                    sed -i 's/^GENERATE_LATEX.*/GENERATE_LATEX = NO/' doxygen.cfg
                    sed -i 's/^GENERATE_RTF.*/GENERATE_RTF   = NO/' doxygen.cfg
                    sed -i 's/^GENERATE_XML.*/GENERATE_XML   = NO/' doxygen.cfg
                    sed -i 's/^GENERATE_MAN.*/GENERATE_MAN   = NO/' doxygen.cfg
                    sed -i 's/^GENERATE_HTML.*/GENERATE_HTML  = YES/' doxygen.cfg

                    # Enable warnings log file output
                    sed -i 's/^WARN_LOGFILE.*/WARN_LOGFILE = doxygen_warnings.log/' doxygen.cfg
                    sed -i 's/^WARNINGS.*/WARNINGS = YES/' doxygen.cfg
                    sed -i 's/^WARN_IF_UNDOCUMENTED.*/WARN_IF_UNDOCUMENTED = YES/' doxygen.cfg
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

        stage('Clone Repo C') {
            steps {
                dir('doxygen-log-parser') {
                    git url: 'https://github.com/gtruecode/doxygen-log-parser.git', branch: 'main'
                }
            }
        }

        stage('Install Python Dependencies') {
            steps {
                sh '''
                    cd doxygen-log-parser
                    pip3 install -r requirements.txt || true
                '''
            }
        }

        stage('Run Python Parser') {
            steps {
                sh 'python3 doxygen-log-parser/parser.py doxygen_warnings.log'
                archiveArtifacts artifacts: 'warnings_output.csv', fingerprint: true
            }
        }
    }
}