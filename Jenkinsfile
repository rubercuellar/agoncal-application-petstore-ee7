pipeline {
    agent {
        docker {
            image 'maven:3.9.16-eclipse-temurin-21'
        }
    }

    environment {
        MAVEN_OPTS = "-Dmaven.repo.local=${WORKSPACE}/.m2/repository"
        SONAR_USER_HOME = "${WORKSPACE}/.sonar"
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timestamps()
    }

    parameters {
        booleanParam(
            name: 'PUBLISH',
            defaultValue: false,
            description: 'Upload the WAR to Artifactory after the Quality Gate passes'
        )
        string(
            name: 'ARTIFACTORY_REPO',
            defaultValue: 'petstore-monolith-release',
            description: 'Artifactory repository key'
        )
    }

    stages {
        stage('Build') {
            steps {
                checkout scm
                sh 'mvn -B -ntp clean compile'
            }
        }

        stage('Testing (JUnit + Jacoco)') {
            steps {
                sh 'mvn -B -ntp test jacoco:report'
                sh 'test -s target/site/jacoco/jacoco.xml'
            }
            post {
                always {
                    junit(
                        testResults: 'target/surefire-reports/TEST-*.xml',
                        allowEmptyResults: true
                    )
                    archiveArtifacts(
                        artifacts: 'target/site/jacoco/jacoco.xml',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        stage('Sonar') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh '''
                        set +x
                        mvn -B -ntp org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                            -Dsonar.projectKey=petstore-monolith \
                            -Dsonar.sources=src/main/java \
                            -Dsonar.tests=src/test/java \
                            -Dsonar.host.url="$SONAR_HOST_URL" \
                            -Dsonar.token="$SONAR_AUTH_TOKEN" \
                            -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml
                    '''
                }

                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Generate and Deploy Artifactory') {
            steps {
                sh 'mvn -B -ntp -DskipTests package'
                archiveArtifacts(
                    artifacts: 'target/applicationPetstore.war',
                    fingerprint: true
                )

                script {
                    if (params.PUBLISH) {
                        def repository = params.ARTIFACTORY_REPO.trim()
                        if (!(repository ==~ /[A-Za-z0-9_.-]+/)) {
                            error('Set ARTIFACTORY_REPO to a valid repository key.')
                        }

                        def pom = readMavenPom file: 'pom.xml'
                        def groupPath = pom.groupId.replace('.', '/')
                        def artifactPath = "${groupPath}/${pom.artifactId}/${pom.version}"
                        def warName = "${pom.artifactId}-${pom.version}.war"

                        def uploadSpec = groovy.json.JsonOutput.toJson([
                            files: [[
                                pattern: 'target/applicationPetstore.war',
                                target: "${repository}/${artifactPath}/${warName}",
                                flat: 'true'
                            ]]
                        ])

                        rtUpload(
                            serverId: 'artifactory',
                            spec: uploadSpec,
                            failNoOp: true
                        )
                    }
                }
            }
        }
    }

    post {
        cleanup {
            deleteDir()
        }
    }
}