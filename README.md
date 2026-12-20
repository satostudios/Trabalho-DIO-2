# Ransomware e keylogger | Segurança até na hora de digitar

**Desafio de projeto da DIO · Estudos sobre segurança em Python**

O que mais me surpreendeu nas aulas foi perceber que precisamos de segurança até na hora de digitar. Pensei em uma situação comum. Quando entro em um site e vejo minha senha escondida atrás de bolinhas, quem está ao meu lado não consegue ler o que escrevi. Mas o que acontece se o risco estiver no próprio computador?

Essa pergunta foi o ponto de partida para comparar duas ameaças. Um keylogger pode comprometer a privacidade enquanto a pessoa digita. Já um ransomware pode impedir que ela acesse os próprios arquivos.

Escolhi a modalidade documental do desafio. Reuni os conceitos estudados, os sinais que merecem atenção e as medidas de proteção. O projeto não inclui código executável ou simulações.

[Estudo sobre ransomware](docs/ransomware.md) · [Estudo sobre keylogger](docs/keylogger.md) · [Prevenção e resposta](docs/defesa.md)

## O que está em risco?

| Pergunta | Ransomware | Keylogger |
| --- | --- | --- |
| Qual é o principal impacto? | Perda de acesso a arquivos ou sistemas. | Exposição do que a pessoa digita. |
| O que a pessoa pode perceber? | Documentos deixam de abrir ou surge uma cobrança de resgate. | O computador pode continuar funcionando normalmente. |
| O que precisa de atenção imediata? | Conter o incidente, preservar evidências e avaliar o alcance dos danos. | Parar de inserir dados sensíveis no aparelho e proteger as contas usando outro dispositivo confiável. |
| O que ajuda na recuperação? | Cópias isoladas, recentes e com restauração testada. | Limpeza do dispositivo, troca de senhas afetadas e revisão das sessões abertas. |

A **disponibilidade** é a possibilidade de usar os dados quando eles são necessários. A **confidencialidade** limita quem pode conhecê-los. A **integridade** diz respeito à preservação do conteúdo contra alterações indevidas. Um incidente pode atingir as três propriedades. Se alguém copia documentos antes de bloqueá-los, recuperar os originais resolve apenas parte do problema.

## Como os temas se relacionam com Python

O material do curso apresenta três recursos que ajudam a discutir a diferença entre uma função legítima e o seu uso indevido.

- **Criptografia.** O Fernet protege o conteúdo e permite verificar se ele foi alterado. A recuperação depende da disponibilidade da chave. Por isso, o controle das chaves é parte da proteção dos dados.
- **Eventos de teclado.** Um aplicativo pode precisar reconhecer atalhos. A finalidade, a autorização e a quantidade de dados coletados importam para a privacidade de quem usa o computador.
- **Comunicação por e-mail.** Um sistema pode enviar avisos de segurança. Esses avisos devem levar apenas as informações necessárias, sem senhas, mensagens pessoais ou conteúdo digitado.

## Reflexão pessoal

Achei incrível que uma ação tão simples quanto digitar exigisse tantos cuidados. Uma senha forte ajuda a evitar que alguém a adivinhe. Se o computador registrar o que escrevo, porém, a dificuldade de adivinhar a senha deixa de ser a questão principal.

Esse foi o aprendizado que mais me marcou. Além de escolher boas senhas, preciso prestar atenção ao dispositivo em que as uso, aos programas que instalo e às permissões que concedo. Se houver suspeita de captura, até a escolha de onde trocar a senha faz diferença.

## Referências

- [DIO · Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger](https://hermes.dio.me/files/assets/650964f8-ee9d-411f-8b6b-bcbb2c66177e.pdf)
- [Cryptography · Fernet e criptografia simétrica autenticada](https://cryptography.io/en/latest/fernet/)
- [CERT.br · Cartilha de Segurança para Internet](https://cartilha.cert.br/)
- [CISA · Guia de prevenção e resposta a ransomware](https://www.cisa.gov/stopransomware/ransomware-guide)
