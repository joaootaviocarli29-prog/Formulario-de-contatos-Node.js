# Formulário de Contato Node.js
 
Projeto da Aula 05: um formulário de contato com front-end em HTML/CSS/JS e back-end em Node.js que valida os dados, confere o reCAPTCHA e envia o e-mail via SMTP.
 
## Tecnologias
 
- Node.js e Express
- Nodemailer (envio por SMTP)
- deep-email-validator (validação do e-mail)
- Google reCAPTCHA v2 ("Não sou um robô")
- Mailtrap Email Testing (caixa de entrada de teste)
 
## Requisitos
 
- Node.js 20 ou superior
- Conta gratuita no [Mailtrap](https://mailtrap.io) (Email Testing)
- Chaves do [Google reCAPTCHA v2](https://www.google.com/recaptcha/admin) com `localhost` nos domínios permitidos
 
## Como rodar
 
1. Instale as dependências:
 
```bash
npm install
```
 
2. Crie o arquivo `.env` a partir do exemplo e preencha com os seus dados:
 
```bash
cp .env.example .env
```
 
   No Windows (CMD): `copy .env.example .env`
 
3. Em `public/contactform.html`, coloque a sua **Site Key** do reCAPTCHA no atributo `data-sitekey`.
 
4. Inicie o servidor:
 
```bash
npm run dev
```
 
5. Abra no navegador: <http://localhost:3200> (ou a porta definida em `PORT`; se não houver, `3000`).
 
> Sempre que alterar o `.env`, pare o servidor (`Ctrl+C`) e inicie de novo.
 
## Variáveis de ambiente
 
| Variável | Descrição |
|---|---|
| `PORT` | Porta do servidor |
| `SMTP_HOST` | Servidor SMTP (ex.: `sandbox.smtp.mailtrap.io`) |
| `SMTP_PORT` | Porta SMTP (ex.: `2525`) |
| `SMTP_USER` | Usuário SMTP |
| `SMTP_PASS` | Senha SMTP |
| `EMAIL_FROM` | Endereço do remetente |
| `EMAIL_TO` | Endereço que recebe as mensagens do formulário |
| `RECAPTCHA_SECRET_KEY` | Chave secreta do reCAPTCHA v2 |
 
## Como funciona
 
1. O navegador envia nome, e-mail, assunto, mensagem e o token do reCAPTCHA para `POST /send-email`.
2. O servidor confere se todos os campos foram preenchidos.
3. O token do reCAPTCHA é verificado na API do Google.
4. O e-mail é validado (formato, erros de digitação e domínios descartáveis).
5. O Nodemailer envia a mensagem via SMTP e o servidor responde com sucesso ou erro.
 
## Observações
 
- As verificações de MX e SMTP do `deep-email-validator` estão desativadas (`validateMx: false` e `validateSMTP: false`), porque dependem da rede (DNS e porta 25), que muitas vezes é bloqueada.
- Com o Mailtrap **Email Testing**, as mensagens aparecem na caixa de teste do Mailtrap e não são entregues a caixas de entrada reais. Para entrega real, use as credenciais de **Email Sending** do Mailtrap ou outro serviço SMTP.
- Nenhuma credencial real deve ser enviada ao repositório: use o `.env.example` como modelo e mantenha o `.env` fora do Git.
 