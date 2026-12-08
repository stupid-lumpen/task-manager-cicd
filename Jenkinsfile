pipeline {
    /*
     * Конвейер выполняется на Linux-агенте с меткой linux-java21-agent
     * (в методичке — windows-java21-agent; здесь вместо bat используется sh).
     */
    agent {
        label 'linux-java21-agent'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    triggers {
        // Опрос Git каждые ~2 минуты (в методичке — SCM Polling, раздел 8.3)
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Получение исходного кода из Git'
                checkout scm
            }
        }

        stage('Toolchain') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
                sh 'git --version'
            }
        }

        // Индивидуальное задание (часть 1, вариант 8): проверка форматирования / статический анализ кода
        stage('Static Analysis') {
            steps {
                echo 'Checkstyle: проверка форматирования и стиля исходного кода'
                sh 'mvn -B -ntp checkstyle:check'
            }
            post {
                always {
                    // Публикация результатов в Warnings NG; при наличии замечаний сборка помечается как FAILURE
                    recordIssues(
                        tools: [checkStyle(pattern: 'target/checkstyle-result.xml')],
                        qualityGates: [[threshold: 1, type: 'TOTAL', unstable: false]]
                    )
                    archiveArtifacts(
                        artifacts: 'target/checkstyle-result.xml',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        stage('Build and Verify') {
            steps {
                echo 'Запуск полной проверки проекта'
                sh 'mvn -B -ntp clean verify'
            }
        }

        stage('Generate Reports') {
            steps {
                echo 'Формирование HTML-отчёта Surefire'
                sh 'mvn -B -ntp surefire-report:report-only'
                echo 'Формирование HTML-отчёта JaCoCo'
                sh 'mvn -B -ntp jacoco:report'
            }
        }
    }

    post {
        always {
            junit(
                allowEmptyResults: true,
                testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'
            )
            archiveArtifacts(
                artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/site/**',
                allowEmptyArchive: true
            )
            publishHTML(target: [
                allowMissing: true,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'target/site/jacoco',
                reportFiles: 'index.html',
                reportName: 'JaCoCo Coverage'
            ])
        }
        success {
            archiveArtifacts(
                artifacts: 'target/task-manager-cicd-1.0.0.jar',
                fingerprint: true
            )
        }
        failure {
            echo 'Pipeline завершился с ошибкой.'
            echo 'Необходимо изучить Console Output и отчёты.'
        }
        unstable {
            echo 'Pipeline имеет статус UNSTABLE.'
            echo 'Необходимо проверить результаты тестирования.'
        }
    }
}
