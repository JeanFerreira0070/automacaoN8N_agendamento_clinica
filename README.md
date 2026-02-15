Workflow 1 — Agendamento Automático

Responsável por receber solicitações de agendamento feitas pelo cliente e tentar criar o evento automaticamente.

Objetivo

Receber dados do paciente

Verificar se é possível agendar automaticamente

Criar evento no Google Calendar

Registrar informações na planilha

Enviar confirmação por e-mail

Fluxo

Entrada via Form Trigger / Webhook

Validação dos campos obrigatórios

Geração de ID (protocolo)

Normalização de data e hora (ISO + fuso Brasil)

Criação do evento no Google Calendar

Atualização da planilha principal com:

status = Agendado

start_iso / end_iso

event_id (ID do Google Calendar)

Envio de e-mail de confirmação ao cliente

Resultado

O cliente recebe confirmação e o evento aparece automaticamente na agenda da clínica.

📌 Workflow 2 — Reagendamento / Atendimento da Recepção

Usado quando:

O horário automático não estava disponível

A recepção entra em contato com o cliente

A recepção define novo horário manualmente

Objetivo

Receber decisão da recepção (agendar ou cancelar)

Criar ou atualizar evento

Atualizar status na planilha

Enviar e-mail ao cliente

Fluxo

Recepção preenche Google Form interno

Trigger detecta nova linha

IF decide:

Agendar → cria ou atualiza evento

Cancelar → segue para fluxo de cancelamento

Atualiza planilha:

status = Agendado ou Cancelado

Envia e-mail correspondente

📌 Workflow 3 — Cancelamento Pós-Agendamento

Usado quando:

O cliente já tinha consulta confirmada

Cliente liga para recepção pedindo cancelamento

Objetivo

Cancelar evento existente no Google Calendar

Atualizar status na planilha

Notificar cliente por e-mail

Fluxo

Recepção preenche Form de Cancelamento

Trigger detecta nova linha

Busca agendamento pelo ID

Obtém event_id salvo

Google Calendar → Delete Event

Atualiza planilha:

status = Cancelado

canceled_at

Envia e-mail de confirmação de cancelamento

🗂 Estrutura de Dados (Planilha Principal)

Campos principais:

id (protocolo)

nome

email

telefone

start_iso

end_iso

status

event_id

created_at

updated_at

canceled_at

🧠 Diferenciais do Projeto

Arquitetura baseada em eventos

Controle por protocolo único

Cancelamento seguro usando event_id

Timezone Brasil padronizado

Fácil expansão para WhatsApp, Telegram ou Chatbot

Separação clara entre automação e decisões humanas

🚀 Tecnologias Utilizadas

n8n (Self-hosted)

Google Forms

Google Sheets

Google Calendar

Gmail

JavaScript / Luxon (para datas)

📈 Possíveis Evoluções

Integração com WhatsApp Cloud API

Lembretes automáticos antes da consulta

Confirmação automática por botão

Dashboard com métricas

Integração com CRM ou prontuário eletrônico
