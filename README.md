# Upload Arquivo .zip para AWS Lambda

Este repositório documenta minha primeira experiência criando e publicando uma **função Lambda na AWS** a partir de um pacote `.zip`.  
O objetivo é registrar todo o processo: desde a criação do código localmente até a sua implementação e execução dentro da AWS Lambda.

A ideia surgiu como forma de **praticar e consolidar meus estudos em AWS do BOOTCAMP SANTANDER CODE GIRLS DIO.me**, explorando na prática como funciona o modelo de deploy via upload manual de pacotes.

---

## 📑 Sumário

1. [Objetivos do projeto](#-objetivos-do-projeto)
2. [Aprendizados](#-aprendizados)

---

## 🎯 Objetivos do projeto

- Desenvolver uma função Lambda localmente.
- Empacotar em `.zip` e fazer upload manual no AWS Lambda.
- Configurar uma API via API Gateway para expor a função como endpoint REST.
- Testar o endpoint HTTP e ver a resposta da função.

---

## 📋 Aprendizados

- O deploy manual com ZIP é simples, mas dá trabalho e pode ser repetitivo.
- API Gateway dá uma exposição HTTP instantânea para o Lambda, transformando-o em uma API REST
