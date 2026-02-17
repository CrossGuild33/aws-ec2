# ☁️ Provisionamento, Monitoramento e Redimensionamento de Amazon EC2

Este projeto documenta o laboratório prático de implementação de um servidor web na AWS, cobrindo desde o lançamento da instância até a gestão de segurança, monitoramento e escalabilidade vertical.

## 🎯 Objetivo
Configurar uma instância EC2 com proteção contra terminação, realizar o deploy automático de um servidor Apache via User Data, ajustar regras de firewall (Security Groups) e realizar o upgrade de recursos (CPU/RAM e Disco).

## 🏗️ Arquitetura do Projeto
O laboratório consistiu em uma arquitetura de camada única dentro de uma VPC:
* **Instância:** Amazon EC2 (t3.micro -> t3.small).
* **Servidor Web:** Apache (httpd).
* **Segurança:** Security Group com regras de entrada restritas e posteriormente liberadas para porta 80.
* **Armazenamento:** EBS Volume (8 GiB -> 10 GiB).

[<img width="3701" height="945" alt="diagramEC2" src="https://github.com/user-attachments/assets/8d308147-7801-47d6-9839-623c7881e1ef" />]

## 🛠️ Tecnologias e Serviços Utilizados
* **AWS EC2:** Criação e gestão de servidores virtuais.
* **Amazon Linux 2023:** Sistema operacional da instância.
* **User Data (Bash Script):** Automação da instalação do servidor web.
* **Amazon CloudWatch:** Monitoramento de métricas de performance.
* **Amazon EBS:** Gerenciamento de volumes de armazenamento.

## 🚀 Etapas do Projeto

### 1. Lançamento com Automação
<img width="1366" height="757" alt="Untitled" src="https://github.com/user-attachments/assets/e3db436e-d0e7-464f-8555-0b0688ea9031" />


A instância foi lançada com um script de **User Data** para automatizar o setup inicial:
```bash
#!/bin/bash
yum -y install httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello From Your Web Server!</h1></html>' > /var/www/html/index.html
```

### 2. Gestão de Segurança (Troubleshooting)
Inicialmente, o acesso ao servidor foi bloqueado por falta de regras no Security Group.

Problema: Timeout ao tentar acessar o IP público.

Solução: Criação de uma regra de entrada para o protocolo HTTP (Porta 80) vindo de 0.0.0.0/0.
<img width="1366" height="757" alt="Untitled2" src="https://github.com/user-attachments/assets/0f1347ef-b82d-40fb-9644-4411272c5d26" />

### 3. Monitoramento e Proteção
Status Checks: Monitoramento de integridade do sistema e da instância.

Termination Protection: Ativação da trava de segurança para impedir a exclusão acidental da instância.

### 4. Escalabilidade Vertical (Resize)
Foi simulada uma necessidade de maior performance, alterando os recursos da máquina:
Instance Type: Upgrade de t3.micro para t3.small (dobro de memória RAM).

EBS Volume: Expansão do disco rígido de 8 GiB para 10 GiB de forma dinâmica.
