pipeline {
    agent any
    environment {
        FULL_IMAGE = "316502579592.dkr.ecr.ap-southeast-1.amazonaws.com/devops-final-assignment-frontend:latest"
        TASK_FAMILY = "frontend-task-definition"
        CLUSTER_NAME = "final-assignment-ecs-cluster"
        SERVICE_NAME = "final-assignment-fe"
        // ID của credential bạn vừa tạo trong Jenkins
        AWS_CRED_ID = "aws-creds" 
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t final-assignment-frontend:latest .'
            }
        }

        stage('Upload image to ECR') {
            steps {
                // Sử dụng block này để truyền Access Key và Secret Key vào lệnh sh
                withCredentials([usernamePassword(credentialsId: "${AWS_CRED_ID}", passwordVariable: 'AWS_SECRET_ACCESS_KEY', usernameVariable: 'AWS_ACCESS_KEY_ID')]) {
                    sh """
                        aws ecr get-login-password --region ap-southeast-1 | docker login --username AWS --password-stdin 316502579592.dkr.ecr.ap-southeast-1.amazonaws.com
                        docker tag final-assignment-frontend:latest ${FULL_IMAGE}
                        docker push ${FULL_IMAGE}
                    """
                }
            }
        }

        stage('Update task definition and force deploy ecs service') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${AWS_CRED_ID}", passwordVariable: 'AWS_SECRET_ACCESS_KEY', usernameVariable: 'AWS_ACCESS_KEY_ID')]) {
                    sh '''
                        # Lấy Task Definition hiện tại
                        TASK_DEFINITION=$(aws ecs describe-task-definition --task-definition ${TASK_FAMILY} --region "ap-southeast-1")
                        
                        # Tạo Task Definition mới bằng cách thay đổi image
                        NEW_TASK_DEFINITION=$(echo $TASK_DEFINITION | jq --arg IMAGE "${FULL_IMAGE}" '.taskDefinition | .containerDefinitions[0].image = $IMAGE | del(.taskDefinitionArn) | del(.revision) | del(.status) | del(.requiresAttributes) | del(.compatibilities) | del(.registeredAt) | del(.registeredBy)')
                        
                        # Đăng ký Task Definition mới
                        NEW_TASK_INFO=$(aws ecs register-task-definition --region "ap-southeast-1" --cli-input-json "$NEW_TASK_DEFINITION")
                        
                        # Lấy Revision mới nhất
                        NEW_REVISION=$(echo $NEW_TASK_INFO | jq '.taskDefinition.revision')
                        
                        # Update ECS Service
                        aws ecs update-service --cluster ${CLUSTER_NAME} --service ${SERVICE_NAME} --task-definition ${TASK_FAMILY}:${NEW_REVISION} --force-new-deployment --region "ap-southeast-1"
                    '''
                }
            }
        }
    }
}