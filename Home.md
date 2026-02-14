# **no-show-prediction-api**

## ⚙️ Lifecycle & System
- 🟢 on_startup()           (Baixa 'model_latest.joblib' do Blob para RAM) ✅
- 🔴 on_shutdown()          (Limpa conexões) ⏳
### GET /health            (Liveness probe para o Azure Container Apps) ✅
### POST /admin/reload     (Força o download de um novo modelo sem reiniciar) -> Pensar em maneiras de não ficar baixando o modelo constantemente ⏳

## 🔮 ML & Inference (O Coração)
### POST  /predict            (Recebe 1 agendamento -> Retorna risco %) 
** falta avaliar os parametros novamente pra ver o que de fato deve ou não ficar (por exemplo, atualmente o id está obrigatório)
1. Receber as informações da predição (ajustar com os novos parâmetros) ✅
2. Baixar o config.yaml ✅
4. Baixar o modelo do blob storage ✅
5. Realizar as predições utilizando o método predict do noshow_lib ✅
### POST  /predict/batch      (Recebe lista de agendamentos -> Retorna lista de riscos) - Adaptar o predict para aceitar a lista ⏳
### POST  /predict/range      (Recebe 1 agendamento + 1 range de dias -> Retorna o risco de faltar em um range de dias em %), minRange=3 maxRange=5, datDesejada = 31/01 - Adaptar o predict para aceitar intervalos de data pelo parâmetro ⏳


## 🏥 App Management (CRUD Operacional)
### GET   /appointments        (Retorna dados da tabela de consultas para a listagem) ⏳
### POST  /appointments        (Cria consulta para a tabela de consultas depois que o usuário confirmar o salvamento) ⏳
### PATCH /appointments/feedback/{id}      (Atualiza o Log: O paciente compareceu? Sim/Não) ⏳
- Após salvar o feedback da consulta, levar o registro da tabela de consultas para a tabela de processamento, passando pelos métodos de processamento e de engenharia de features, salvando posteriormente na tabela de treinamento (no-show-lib)
### GET   /patients/score      (Listagem dos pacientes para o cálculo individual do score, se der tempo de fazer) -> Linkar com a tela de pacientes ⏳

## 🔐 Auth (Segurança) -> Não é recomendável deixar aqui, mas deixamos para não esquecer que é importante. Utilizaremos provavelmente o Kong para isso
### POST /auth/login          (Recebe credenciais -> Retorna JWT Token) ⏳
### POST /auth/register       (Cria novo usuário/clínica - NOVO) ⏳
### POST /auth/refresh        (Renova o token expirado) ⏳
### GET  /auth/me             (Retorna dados do usuário logado p/ Frontend) ⏳

## 📊 Analytics & Dashboard -> Será depois que tudo estive pronto