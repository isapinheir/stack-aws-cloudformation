# ⚙️ Implementando sua primeira stack com AWS CloudFormation

A proposta é aplicar conceitos de Infraestrutura como Código (IaC), explorando versionamento, reutilização de templates e boas práticas no provisionamento.

## AWS CloudFormation e Stacks

O CloudFormation faz parte de um conceito conhecido como IaC (Infrastructure as Code/Infraestrutura como Código). Ao invés de utilizar a interface gráfica da AWS para criar e gerenciar instâncias e security groups, podemos automatizar esse processo utilizando um arquivo ```yaml/json```, que será chamado de **template**. O CloudFormation lê o template e faz o que está sendo pedido nele.
Quando esse código é executado, a AWS cria uma stack, empilhando todos os recursos que foram criados numa unidade lógica.

### Benefícios

* Padronização: A mesma infraestrutura pode ser usada várias vezes.
* Controle de Versão: Como agora toda a configuração está descrita num código, armazenar e versionar ela se torna muito mais fácil.
* Destruição limpa: Stacks são gerenciadas como uma coisa só, então não há preocupações em gerencia-la.  Quando uma stack é apagada, nada fica para trás, consumindo recursos.

## Desafio

Automação de infraestrutura em nuvem por meio da criação e execução de templates em YAML/JSON. 

### Estrutura do template

```ec2.yaml```: O template que vai criar a instância EC2, definindo seu tipo e seu sistema operacional. Logo após, ele instala, inicializa e configura o servidor Apache para iniciar automaticamente sempre que a máquina for ligada e deixa uma mensagem na página web. Por último, Cria um grupo de segurança que abre a porta 80 (usada para navegação comum de sites), permitindo o acesso ao servidor. 

```yaml
Description: Configurar servidor Apache com grupo de segurança.
Resources:
  InstanciaTeste: # configuração da instância
    Type: AWS::EC2::Instance
    Properties:
      AvailabilityZone: us-east-1a
      ImageId: ami-0ed9277fb7eb570c9
      InstanceType: t2.micro
      Tags :
        - Key: "Name"
          Value: ""
      UserData:
        Fn::Base64: # comando bash para criar o servidor
          !Sub |
            #!/bin/bash -xe
            yum install -y httpd.x86_64
            systemctl start httpd.service
            systemctl enable httpd.service
            echo "<h1>Olá $(hostname -f)</h1>" > /var/www/html/index.html
      SecurityGroups:
      - !Ref GrupoSeguranca

  GrupoSeguranca: # cria o grupo de segurança
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Acesso Liberado Porta 80
      SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: 80
        ToPort: 80
        CidrIp: 0.0.0.0/0

```
