# terraform-study-2026

Laboratório pessoal de estudo de Terraform para provisionamento de infraestrutura na AWS.

## O que é criado

| Recurso | Detalhes |
|---|---|
| VPC | CIDR configurável via `.tfvars`, com suporte e hostnames DNS habilitados |
| Subnets públicas | 1 por AZ (`var.az_count`), com IP público automático (`map_public_ip_on_launch = true`) |
| Subnets privadas | 1 por AZ (`var.az_count`), range `+100` no terceiro octeto |
| Internet Gateway | Anexado à VPC |
| NAT Gateway | Opcional (`enable_nat_gateway = true`), provisionado na primeira subnet pública com EIP dedicado |
| Route tables | Pública (`0.0.0.0/0` via IGW) e privada (`0.0.0.0/0` via NAT Gateway quando habilitado) |
| Security Group | SSH (porta 22/TCP) liberado apenas para `${my_ip}/32`, tráfego livre interno entre recursos do mesmo SG (`self = true`) e egress irrestrito |
| EC2 (`ec2-large`) | Ubuntu 24.04 LTS (`gp3` root de 30 GB criptografado), `c7i-flex.large`, IMDSv2 obrigatório (`hop_limit = 2`), IP privado fixo na segunda subnet pública (`public[1]`), IP público associado e `user_data` para hostname e `apt-get upgrade` |

> Todos os recursos recebem as `default_tags` definidas no provider AWS em [backend.tf](backend.tf): `Project`, `Env`, `ManagedBy = "terraform"` e `Owner = "carl"`.

## Pré-requisitos

- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.10 (o `required_version` em [backend.tf](backend.tf) é `>= 1.2`, mas o native S3 locking com `use_lockfile = true` requer `>= 1.10`)
- Provider AWS (`hashicorp/aws` `~> 5.92`)
- [AWS CLI](https://aws.amazon.com/cli/) configurado (`aws configure`)
- Um EC2 Key Pair existente na região alvo (`carl-terraform` por padrão)

## Uso rápido

```bash
# Inicializar (backend S3 já ativo em backend.tf)
terraform init

# Planejar
TF_VAR_my_ip=$(curl -s ifconfig.me) terraform plan -var-file="environments/test.tfvars"

# Aplicar
TF_VAR_my_ip=$(curl -s ifconfig.me) terraform apply -var-file="environments/test.tfvars"

# Destruir
TF_VAR_my_ip=$(curl -s ifconfig.me) terraform destroy -var-file="environments/test.tfvars"
```

## Ambientes disponíveis (`environments/`)

| Arquivo | `environment` | `vpc_cidr` | `az_count` | `enable_nat_gateway` | `instance_type` | `ec2_volume_gb` |
|---|---|---|---|---|---|---|
| `environments/test.tfvars` | `test` | `10.0.0.0/16` | `2` | `false` | `c7i-flex.large` | `30` |
| `environments/qa.tfvars` | `qa` | `10.1.0.0/16` | `2` | `false` | `c7i-flex.large` | `30` |
| `environments/staging.tfvars` | `staging` | `10.2.0.0/16` | `2` | `false` | `c7i-flex.large` | `30` |
| `environments/prod.tfvars` | `prod` | `10.3.0.0/16` | `3` | `false` | `c7i-flex.large` | `30` |

## Variáveis principais

| Variável | Padrão | Descrição |
|---|---|---|
| `aws_region` | `us-east-2` | Região AWS |
| `project_name` | `carldev-lab` | Prefixo de todos os recursos (apenas minúsculas, números e hífen) |
| `environment` | — | `test`, `qa`, `staging` ou `prod` (obrigatório) |
| `my_ip` | — | Seu IP público para a regra de ingress SSH na porta 22 (obrigatório) |
| `vpc_cidr` | `10.0.0.0/16` | CIDR da VPC |
| `az_count` | `2` | Número de Availability Zones (mínimo `2` devido ao uso de `public[1]` na EC2) |
| `enable_nat_gateway` | `false` | Habilitar NAT Gateway para subnets privadas |
| `key_name` | `carl-terraform` | Nome do EC2 Key Pair existente |
| `instance_type` | `c7i-flex.large` | Tipo da instância EC2 |
| `ec2_volume_gb` | `30` | Tamanho do volume EBS root em GB |

## Outputs

| Output | Descrição |
|---|---|
| `vpc_id` | ID da VPC criada |
| `vpc_cidr_block` | CIDR da VPC |
| `public_subnet_ids` | IDs das subnets públicas |
| `private_subnet_ids` | IDs das subnets privadas |
| `ec2_large_ssh` | Comando SSH pronto para uso (`ssh -i ~/.ssh/<key_name>.pem ubuntu@<ip>`) ou instrução para SSM/EC2 Instance Connect se `key_name` for `null` |

## Backend remoto (S3)

O backend S3 está ativo em [backend.tf](backend.tf) usando **native S3 locking** (`use_lockfile = true`):

```hcl
backend "s3" {
  bucket       = "carldev-lab-tfstate"
  key          = "terraform.tfstate"
  region       = "us-east-2"
  use_lockfile = true
  encrypt      = true
}
```

Para provisionar o bucket pela primeira vez:

```bash
bash s3-bucket.sh
```

> O script [s3-bucket.sh](s3-bucket.sh) cria o bucket `carldev-lab-tfstate` (com versionamento, criptografia AES256 e bloqueio de acesso público) e também cria a tabela DynamoDB `carldev-lab-tflock` (não utilizada pelo `backend.tf` atual com `use_lockfile = true`).

## CI/CD (GitHub Actions)

| Workflow | Gatilho | Ação |
|---|---|---|
| `terraform-plan.yml` | PR para `main` (ignora `README.md`) | `terraform plan -var-file="environments/prod.tfvars"` |
| `terraform-apply.yml` | Push para `main` (ignora `README.md`) | `terraform apply -auto-approve -var-file="environments/prod.tfvars"` |

Secrets configurados no repositório:

- `AWS_ACCESS_KEY_ID` e `AWS_SECRET_ACCESS_KEY` (autenticação AWS na região `us-east-2`)
- `MY_PUBLIC_IP` (injetado como `TF_VAR_my_ip`)

O workflow de `apply` executa no GitHub Environment **`production`** (suporta gate de aprovação manual).

## Estrutura de arquivos

```
.
├── backend.tf                    # Versões, provider AWS (default_tags) e backend S3
├── variables.tf                  # Declaração e validações das variáveis
├── locals.tf                     # Valores derivados (AZs e config da EC2)
├── network.tf                    # VPC, subnets, IGW, NAT Gateway, route tables e SG
├── infra.tf                      # Data source da AMI Ubuntu 24.04 e instância EC2
├── outputs.tf                    # Outputs da infraestrutura
├── s3-bucket.sh                  # Script de bootstrap do bucket S3 de state
├── environments/
│   ├── test.tfvars
│   ├── qa.tfvars
│   ├── staging.tfvars
│   └── prod.tfvars
└── .github/workflows/
    ├── terraform-plan.yml
    └── terraform-apply.yml
```
