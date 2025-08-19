# Projeto DevOps – CloudFit API

## 🎯 Objetivo

Criar um ambiente simples para hospedar uma API REST de monitoramento de atividades físicas em tempo real, usando Infrastructure as Code (IaC) com Terraform e CI/CD com GitHub Actions.

## 📋 Pré-requisitos

- Python 3.8+
- Git
- Terraform (para infraestrutura)
- Conta AWS (para deploy)

## 🚀 Como rodar localmente

### 1. Clone o repositório

```bash
git clone https://github.com/<usuario>/cloudfit-devops.git
cd cloudfit-devops/api
```

### 2. Crie um ambiente virtual e instale dependências

```bash
# Criar ambiente virtual
python -m venv venv

# Ativar ambiente virtual
# No Windows:
venv\Scripts\activate
# No Linux/Mac:
source venv/bin/activate

# Instalar dependências
pip install -r requirements.txt
```

### 3. Execute a API

```bash
python app.py
```

### 4. Teste a aplicação

Acesse: [http://localhost/status](http://localhost/status)

## 🏗️ Estrutura do Projeto

```
cloudfit-devops/
├── api/
│   ├── app.py
│   ├── requirements.txt
│   └── tests/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── .github/
│   └── workflows/
│       └── ci-cd.yml
└── README.md
```

## 🛠️ Infraestrutura

### Especificações

- **Provedor**: AWS
- **Recursos**: 
  - EC2 (t2.micro)
  - Security Group (porta 80 aberta)
- **Provisionamento**: Terraform

### Deploy da Infraestrutura

```bash
cd terraform/
terraform init
terraform plan
terraform apply
```

## 🔄 CI/CD Pipeline

### Funcionalidades

- ✅ Testes automáticos com pytest
- 🚀 Deploy simulado via GitHub Actions
- 🔍 Verificação de qualidade de código
- 📦 Build automatizado

### Workflow

1. **Push/Pull Request** → Trigger automático
2. **Testes** → Execução do pytest
3. **Build** → Preparação da aplicação
4. **Deploy** → Simulação de deploy

## 📊 Endpoints da API

### Status da API
```
GET /status
```
Retorna o status atual da API

### Monitoramento de Atividades
```
GET /activities
POST /activities
```

## 🧪 Executar Testes

```bash
# Instalar dependências de desenvolvimento
pip install pytest

# Executar testes
pytest tests/
```

## 🔧 Configuração do Ambiente

### Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
AWS_ACCESS_KEY_ID=sua_access_key
AWS_SECRET_ACCESS_KEY=sua_secret_key
AWS_REGION=us-east-1
```

## 📝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 🏷️ Versioning

Este projeto usa [Semantic Versioning](http://semver.org/) para versionamento.

## 👥 Autores

- **Alexandre Dias de Souza** - *Projeto DevOps com GitHub Copilot* - [alexandresouza-gft](https://github.com/alexandresouza-gft)

## 📄 Licença

Este projeto está licenciado sob a MIT License - veja o arquivo [LICENSE.md](LICENSE.md) para detalhes.

## 📚 Recursos Adicionais

- [Documentação do Terraform](https://www.terraform.io/docs)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)

---

**CloudFit DevOps** - Monitoramento de atividades físicas em tempo real 🏃‍♂️💪
