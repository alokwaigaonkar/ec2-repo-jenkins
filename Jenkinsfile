pipeline {
    agent any

    environment {
        PATH = "/usr/local/bin:${env.PATH}"
        AWS_ACCESS_KEY_ID     = credentials('aws_secret_key')
        AWS_SECRET_ACCESS_KEY = credentials('aws_secret_access_key')
        AWS_DEFAULT_REGION    = 'ap-south-1'
    }

    stages {

        // stage('Terraform Init') {
        //     steps {
        //         sh 'terraform init'
        //     }
        // }

        // stage('Terraform Plan') {
        //     steps {
        //         sh 'terraform plan'
        //     }
        // }

        // stage('Terraform Apply') {
        //     steps {
        //         sh 'terraform apply -auto-approve'
        //     }
        // }
        stage('Terraform destroy'){
            steps{
                sh 'terraform destroy -auto-approve'
    }
}
    }
}
