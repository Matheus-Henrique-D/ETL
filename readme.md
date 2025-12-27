# Santander Dev Week 2023 - ETL com Gemini AI

Este projeto realiza um processo de **ETL (Extract, Transform, Load)** integrando Python, Pandas e a API de Inteligência Artificial do Google (Gemini).

## 📋 Fluxo do Projeto
1. **Extract**: Leitura de uma base de clientes em formato Excel (`teste.xlsx`).
2. **Transform**: Geração de mensagens de marketing personalizadas via IA baseadas no status financeiro do cliente.
3. **Load**: Exportação dos dados enriquecidos para um novo arquivo Excel (`relatorio_finalizado.xlsx`).

## 🛠️ Tecnologias
- Python 3.x
- Pandas & Openpyxl
- Google Generative AI (Gemini API)
- Python-dotenv

## ⚙️ Configuração
1. Obtenha sua API Key no [Google AI Studio](https://aistudio.google.com/).
2. Crie um arquivo `.env` na raiz do projeto:
   ```text
   CHAVE_API=SUA_CHAVE_AQUI 