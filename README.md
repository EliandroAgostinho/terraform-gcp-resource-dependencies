📘 README.md — Terraform GCP Resource Dependencies
Infraestrutura como Código (IaC) com Terraform no Google Cloud, demonstrando dependências explícitas entre recursos, organização modular e boas práticas de provisionamento.

🚀 Visão Geral
Este repositório contém a implementação do laboratório “Criando Dependências de Recursos com Terraform”, realizado no Google Cloud Skills Boost.

O objetivo é demonstrar como o Terraform gerencia dependências entre recursos, garantindo que a criação ocorra na ordem correta.
A infraestrutura provisionada inclui:

Uma instância Compute Engine principal

Um bucket Google Cloud Storage

Uma segunda instância Compute Engine que depende explicitamente da criação do bucket

🧱 Arquitetura dos Recursos
┌──────────────────────────┐
│  google_compute_instance  │  (VM 1)
│      terraform-instance   │
└───────────────┬──────────┘
                │
                ▼
┌──────────────────────────┐
│   google_storage_bucket   │  (Bucket)
│   example_bucket          │
└───────────────┬──────────┘
                │ depends_on
                ▼
┌──────────────────────────┐
│  google_compute_instance  │  (VM 2)
│   terraform-instance-2    │
└──────────────────────────┘

A segunda VM só é criada após o bucket existir, graças ao bloco:

depends_on = [google_storage_bucket.example_bucket]


📂 Estrutura do Projeto
tfinfra/
│
├── provider.tf          # Configuração do provider Google Cloud
├── variables.tf         # Variáveis utilizadas nos recursos
├── instance.tf          # Primeira instância Compute Engine
├── exp.tf               # Bucket + segunda instância com dependência
├── outputs.tf           # Outputs do Terraform
└── .gitignore           # Exclusões (state, cache, etc.)


⚙️ Recursos Criados
🖥️ Instância Compute Engine (VM 1)
Tipo: e2-micro

Imagem: Debian 11

Rede: default

🗄️ Bucket Google Cloud Storage
Nome único global

Região: US

Configuração de website estático (index + 404)

🖥️ Instância Compute Engine (VM 2)
Tipo: e2-micro

Imagem: Debian 11

Depende do bucket

🧩 Dependência explícita
O ponto central do laboratório é o uso de dependências manuais:
depends_on = [google_storage_bucket.example_bucket]

Isso força o Terraform a:

Criar o bucket

Só depois criar a segunda VM

Mesmo que o Terraform consiga inferir dependências automaticamente, este exemplo demonstra como controlar a ordem de criação quando necessário.

▶️ Como Executar
1. Inicializar o Terraform: terraform init

2. Validar o plano: terraform plan

3. Aplicar a infraestrutura: terraform apply
yes

4. Destruir a infraestrutura (opcional): terraform destroy

🛡️ Boas Práticas Aplicadas
✔ Organização modular dos ficheiros
✔ Uso de depends_on para dependências explícitas
✔ Nome de bucket válido e globalmente único
✔ .gitignore configurado para evitar subir estado e cache
✔ Provisionamento limpo e reproduzível
✔ Repositório versionado via SSH (sem tokens inseguros)

📚 Aprendizados
Como estruturar projetos Terraform de forma limpa

Como lidar com erros de bucket name no GCP

Como usar dependências explícitas entre recursos

Como versionar projetos Terraform com Git + SSH

Como interpretar erros comuns do Terraform e GitHub
