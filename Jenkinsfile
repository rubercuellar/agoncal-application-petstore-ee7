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
            description: 'Upload the WAR after a successful Quality Gate'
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
                deleteDir()
                checkout scm
                sh 'mvn -B -ntp clean compile'
            }
        }

        stage('Testing (JUnit + JaCoCo)') {
            steps {
                sh 'mvn -B -ntp test jacoco:report'
                sh 'test -s target/site/jacoco/jacoco.xml'
            }
            post {
                always {
                    junit 'target/surefire-reports/TEST-*.xml'
                    archiveArtifacts(
                        artifacts: 'target/site/jacoco/jacoco.xml',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        stage('Sonar') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        set +x
                        export SONAR_TOKEN="$SONAR_AUTH_TOKEN"
                        mvn -B -ntp org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                            -Dsonar.projectKey=petstore-monolith \
                            -Dsonar.host.url="$SONAR_HOST_URL" \
                            -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package WAR') {
            steps {
                sh 'mvn -B -ntp -DskipTests package'
                archiveArtifacts(
                    artifacts: 'target/applicationPetstore.war',
                    fingerprint: true
                )
            }
        }

        stage('Publish to Artifactory') {
            when {
                expression { params.PUBLISH }
            }
            steps {
                script {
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

    post {
        cleanup {
            deleteDir()
        }
    }
}