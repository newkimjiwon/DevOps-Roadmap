# Terraform (IaC) 학습 자료

## 개요

Terraform은 Infrastructure as Code(IaC) 도구로, 인프라를 코드로 정의하고 관리합니다.

## 학습 목표

- [ ] Terraform 기본 문법 (HCL)
- [ ] Provider 설정 (AWS, GCP, Azure)
- [ ] 리소스 및 데이터 소스
- [ ] 변수 및 출력
- [ ] 모듈 작성 및 재사용
- [ ] State 관리
- [ ] Workspace 활용
- [ ] 보안 및 Best Practices

## 디렉토리 구조

```
terraform/
├── modules/           # 재사용 가능한 모듈
│   ├── vpc/
│   ├── ec2/
│   └── rds/
├── environments/      # 환경별 설정
│   ├── dev/
│   ├── staging/
│   └── prod/
├── examples/         # 예제 코드
└── docs/            # 학습 노트
```

## 주요 개념

### 1. 기본 구조

```hcl
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  
  backend "s3" {
    bucket = "terraform-state"
    key    = "prod/terraform.tfstate"
    region = "ap-northeast-2"
  }
}

provider "aws" {
  region = var.aws_region
}
```

### 2. 리소스 정의

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  
  tags = {
    Name        = "web-server"
    Environment = var.environment
  }
}
```

### 3. 변수 및 출력

```hcl
# variables.tf
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "ap-northeast-2"
}

# outputs.tf
output "instance_ip" {
  description = "Public IP of instance"
  value       = aws_instance.web.public_ip
}
```

### 4. 모듈

```hcl
module "vpc" {
  source = "./modules/vpc"
  
  vpc_cidr = "10.0.0.0/16"
  environment = "production"
}
```

## Best Practices

1. **State 원격 저장**: S3, Terraform Cloud 사용
2. **모듈화**: 재사용 가능한 모듈 작성
3. **변수 활용**: 하드코딩 지양
4. **버전 관리**: Provider 버전 고정
5. **보안**: Sensitive 데이터 암호화
6. **코드 리뷰**: terraform plan 결과 검토

## 유용한 Terraform 명령어

```bash
# 초기화
terraform init

# 계획 확인
terraform plan

# 적용
terraform apply

# 삭제
terraform destroy

# 포맷팅
terraform fmt

# 검증
terraform validate

# State 조회
terraform state list
terraform state show <resource>

# Workspace
terraform workspace list
terraform workspace new dev
terraform workspace select prod
```

## 참고 자료

- [Terraform 공식 문서](https://www.terraform.io/docs)
- [AWS Provider 문서](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
