```groovy
pipeline {

    // Run on a Windows Jenkins agent
    agent any

    options {
        timestamps()
    }

    environment {
        STAGING_DIR = 'C:\\Jenkins\\staging\\Food-Delivery-App'
    }

    stages {

        // Stage 1: Checkout source code
        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        // Stage 2: Validate application files
        stage('2. Validation') {
            steps {
                echo 'Validating application files'

                powershell '''
                    if (!(Test-Path "index.html")) {
                        throw "Application file is missing"
                    }

                    $content = Get-Content "index.html" -Raw

                    if ($content -notmatch "Food Delivery Application") {
                        throw "Application validation failed"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Required food menu content is missing"
                    }

                    Write-Host "Application validation successful"
                '''
            }
        }

        // Stage 3: Build and package application
        stage('3. Build and Package') {
            steps {
                echo 'Creating application package'

                powershell '''
                    if (Test-Path "food-delivery.zip") {
                        Remove-Item "food-delivery.zip" -Force
                    }

                    Compress-Archive `
                        -Path "index.html" `
                        -DestinationPath "food-delivery.zip" `
                        -Force

                    Write-Host "Application package created"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                                 fingerprint: true
            }
        }

        // Stage 4: Deploy application to staging
        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'

                powershell '''
                    New-Item -ItemType Directory `
                        -Path $env:STAGING_DIR `
                        -Force | Out-Null

                    # Remove old deployed files
                    Get-ChildItem -Path $env:STAGING_DIR -Force `
                        -ErrorAction SilentlyContinue |
                        Remove-Item -Recurse -Force

                    Expand-Archive `
                        -Path "food-delivery.zip" `
                        -DestinationPath $env:STAGING_DIR `
                        -Force

                    Write-Host "Deployment to staging successful"
                '''
            }
        }

        // Stage 5: Smoke testing
        stage('5. Smoke Testing') {
            steps {
                echo 'Checking staging deployment'

                powershell '''
                    $app = Join-Path $env:STAGING_DIR "index.html"

                    if (!(Test-Path $app)) {
                        throw "Staging deployment failed: index.html not found"
                    }

                    $content = Get-Content $app -Raw

                    if ($content -notmatch "Food Delivery Application") {
                        throw "Staging application heading verification failed"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Staging food menu verification failed"
                    }

                    Write-Host "Staging smoke test passed"
                '''
            }
        }
    }

    // Post-build actions
    post {
        success {
            echo 'SUCCESS: Application deployed and verified in staging.'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed. Check Console Output.'
        }
    }
}
```