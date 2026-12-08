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

    // Индивидуальное задание (часть 2, вариант 8): ручной запуск с выбором режима тестирования
    parameters {
        choice(
            name: 'TEST_MODE',
            choices: ['FULL', 'UNIT_ONLY', 'INTEGRATION_ONLY'],
            description: 'FULL — все тесты; UNIT_ONLY — только модульные (Surefire); INTEGRATION_ONLY — только интеграционные (Failsafe)'
        )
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
                    // ignoreFailedBuilds: false — иначе Warnings NG пропускает запись при уже неуспешной сборке
                    recordIssues(
                        tools: [checkStyle(pattern: 'target/checkstyle-result.xml')],
                        ignoreFailedBuilds: false,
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
                script {
                    // При запуске по опросу SCM параметры не заданы — используется FULL
                    def mode = params.TEST_MODE ?: 'FULL'
                    currentBuild.description = "TEST_MODE=${mode}"
                    // Режим тестирования -> флаги Maven (см. свойства skipUTs / skipITs в pom.xml)
                    def flags = ''
                    switch (mode) {
                        case 'UNIT_ONLY':
                            flags = '-DskipITs=true'    // пропустить интеграционные тесты (Failsafe)
                            break
                        case 'INTEGRATION_ONLY':
                            flags = '-DskipUTs=true'    // пропустить модульные тесты (Surefire)
                            break
                        default:
                            flags = ''                  // FULL: все тесты
                    }
                    echo "Режим тестирования: ${mode}; флаги Maven: '${flags}'"
                    sh "mvn -B -ntp clean verify ${flags}"
                }
            }
        }

        stage('Generate Reports') {
            steps {
                echo 'Формирование HTML-отчёта Surefire (если модульные тесты выполнялись)'
                sh 'if [ -d target/surefire-reports ]; then mvn -B -ntp surefire-report:report-only; else echo "Surefire reports are absent."; fi'
                echo 'Формирование HTML-отчёта JaCoCo (если есть данные покрытия)'
                sh 'if [ -f target/jacoco.exec ]; then mvn -B -ntp jacoco:report; else echo "JaCoCo execution data is absent."; fi'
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
