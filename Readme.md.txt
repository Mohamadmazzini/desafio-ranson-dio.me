
Desafio DIO sanntander cibersegurança: Simulação e Análise de Malware com Python


Este projeto foi desenvolvido como parte do Bootcamp Santander de Cibersegurança e tem como objetivo implementar e analisar o comportamento de malwares simulados (Ransomware e Keylogger) em um ambiente de laboratório estritamente controlado, com fins educacionais e de pesquisa. O foco é compreender o funcionamento das ameaças e, sobretudo, documentar as medidas de mitigação e prevenção.

Aviso de Segurança e Escopo

Estes scripts são para fins educacionais e NÃO devem ser executados em sistemas de produção ou de uso diário. O código simula a lógica de ataques, mas deve ser executado exclusivamente em Máquinas Virtuais (VMs) isoladas ou sandboxes.

Ademais, por segurança os códigos são estão postados em sua totalidade, haja vista o risco de exposição de codigo malicioso.


I. Ransomware Simulado: Criptografia de Dados (AES-256)

Esta seção simula o ataque de sequestro de dados (Ransomware), onde arquivos são criptografados e a chave de descriptografia é solicitada como "resgate". A biblioteca pyaes foi utilizada para a implementação da cifra AES-256.


I.a. Funcionalidades Implementadas

a) Componente

b) Função

c) Defesa Associada

d) Encrypter

e) Criptografa arquivos usando AES-256, gera uma chave aleatória e exclui o arquivo original após a criptografia bem-sucedida (simulação de Ransomware destrutivo).

f) Detecção de I/O de disco anômala (EDR/XDR).

g) Decrypter

h) Descriptografa os arquivos (.vnsrx) mediante a inserção da chave correta.

i) Demonstra que a única forma de recuperação sem backup é a chave.

j) Geração de Chave

l) os.urandom(32) garante uma chave de 256 bits criptograficamente segura.

Segurança da chave é a base do ataque. Se a chave for perdida, a descriptografia é inviável.


I.b. Código do Criptografador (encrypter.py)

Para o desafio foi criado o seguinte código criptografador:

import os
import pyaes
import random
import string

...

   print("Todos os arquivos foram criptografados.")

if __name__ == "__main__":
   main()



I.c. Código do Descriptografador (decrypter.py)

Para a realização do desafio foi desenvolvido o seguinte código decriptografador:


import os
import pyaes

def decrypt_file(file_name, key):
   """Descriptografa um arquivo usando AES-256 (CTR) e remove o criptografado."""
   try:
       # Lê os dados do arquivo criptografado
       with open(file_name, "rb") as file:
           encrypted_data = file.read()

....

   else:
       print("Nenhum arquivo criptografado com a extensão .vnsrx foi encontrado no diretório atual.")

if __name__ == "__main__":
   main()


I.d. Arquivo de Teste

Para simular um ambiente de ataque, gerado um arquivo de teste (arquivo teste.word)


II. Keylogger Simulado


Esta simulação demonstrou a capacidade de um malware de capturar dados sensíveis do usuário. O script utiliza a biblioteca pynput para criar um listener de teclado e a biblioteca smtplib para simular a exfiltração (envio) furtivo do log de teclas por e-mail.

Para a execução do testee foi criado um arquivo chamado "keylogger.py" e outro "Keylogger e Exfiltração de Dados.txt"


II.a. O que o Keylogger Simulado Faz

O Keylogger realzia a captura de dados sensíveis, como credenciais de login e comunicações, e sua exfiltração para um atacante.

Captura: Utiliza hooks do sistema operacional para interceptar os eventos de pressionamento de tecla.

Furtividade: É projetado para rodar em segundo plano sem a interação do usuário.

Exfiltração: Implementa a lógica para enviar periodicamente o arquivo de log (.txt) por e-mail (usando "smtplib") ou outro canal de comando e controle (C2).



III. Estratégias de Mitigação e Prevenção

Esta seção visa abordar como o funcionamento do malware é traduzida em defesas práticas. Para tal se apresentará tipos de ameaças, meios de prevenlas e os mecanismos de detecção e/ou mitigação delas:


III.a.Ransomware:

Meio de mitigação: Implementar varios Backups. Mantendo cópias estas dos dados, em tipos diferentes de mídia, sendo estas à locações em ambiente off-site/offline. Isso garante a recuperação sem pagar o resgate.

Mecanismo de detectção: Análise Comportamental (EDR/XDR). Detectando o processo de criptografia em massa de arquivos, mesmo que o malware seja novo e não reconhecido pelo AV. 


III.b.Keylogger:

Meio de mitigação: Introduzir Autenticação Multifator (MFA). Assim um atacante, mesmo com a senha capturada, não conseguirá acesso sem o segundo fator de autenticação (código no celular). 

Mecanismo de detectção: Possuir Antivírus Heurístico, o qual analisa o código em busca de APIs de baixo nível que monitoram o teclado (keyboard hooks) e bloqueia a execução.


III.c.Exfiltração de Dados:

Mecanismo de detectção: Uso de Firewall e DLP (Data Loss Prevention). Aplicar monitoramento e bloquear tráfego de saída incomum, especialmente conexões não autenticadas via "smtplib" para servidores de e-mail externos. 

Meio de mitigação: Implementar o princípio do menor privilégio. Garantindo que aplicativos não essenciais não tenham permissão para acessar ou modificar arquivos confidenciais ou se comunicar com a rede.



III.d.Vetores gerais de invasão:

Mecanismo de detectção: Investir em conscientização, com treinamento de usuário contra "Phishing" e engenharia social, que são os principais vetores de entrega de malwares. 

Meio de mitigação: Manter o SO e softwares atualizados e usar ambientes virtuais para abrir anexos suspeitos.



IV. Conclusão e Aprendizados

A simulação prática destes malwares em Python demonstrou a simplicidade e a eficácia destas ameaças digitais quando não há defesas adequadas. O exercício reforça que a melhor linha de defesa não está apenas em softwares, mas em estratégias de backup robustas, MFA e conscientização do usuário.
