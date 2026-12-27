pipeline{
    agent any
    stages { 
        stage('Checkout SCM'){
           steps{
            checkout scm
            echo "Code checked out successfully"
           }
        }

        stage('Install Tools'){
            steps{
                sh "sudo apt update"
                sh "sudo apt install nodejs npm nginx -y"
                echo "Node js and npm installed successfully"
            }
        }

         stage('Install dependencies'){
            steps{
                sh "sudo npm install" 
                echo "dependencies installed successfully"
            }

        } 
        
        stage('Build'){
            steps{
                sh "npm run build"
                echo "Build completed successfully"
            }
        
        }

         stage('deploy'){
           steps{
                sh "sudo cp -r ./dist/* /var/www/html/"
                sh "sudo systemctl restart nginx"
                echo "build successfully"
           }
        }

    }
}