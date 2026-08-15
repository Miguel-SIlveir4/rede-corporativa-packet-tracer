# Rede Corporativa Segmentada e Segura

Projeto desenvolvido no Cisco Packet Tracer com o objetivo de simular uma rede corporativa organizada, segmentada e protegida. A estrutura foi dividida por setores para facilitar a administração da rede e controlar a comunicação entre diferentes grupos de usuários.

## Sobre o projeto

A rede representa uma empresa com cinco áreas principais:

- Administrativo
- Financeiro
- TI
- Servidores
- Visitantes/Wi-Fi

Cada setor utiliza sua própria VLAN e faixa de endereçamento IP. Dessa forma, os dispositivos ficam separados de maneira lógica, mesmo quando compartilham a mesma infraestrutura física.

## Topologia

A topologia foi organizada visualmente em formato de pirâmide:

- Servidores no topo;
- Administrativo e Financeiro no nível intermediário;
- TI e Visitantes/Wi-Fi na base.

> Adicione aqui uma captura de tela da topologia no Packet Tracer.

<!-- Exemplo: ![Topologia da rede](imagens/topologia.png) -->

## Recursos implementados

- Segmentação da rede por VLANs;
- Roteamento entre VLANs;
- Distribuição automática de endereços IP por DHCP;
- Regras de acesso por meio de ACLs;
- Acesso remoto seguro aos equipamentos utilizando SSH;
- Port Security nas portas de acesso dos switches;
- BPDU Guard para proteção contra conexões indevidas de switches;
- Rede Wi-Fi separada para visitantes;
- Área exclusiva para servidores internos.

## Objetivos de segurança

A segmentação reduz o acesso desnecessário entre os setores. A rede de visitantes permanece separada da rede interna, enquanto as ACLs controlam quais áreas podem acessar serviços e equipamentos específicos. As configurações de segurança nos switches também ajudam a impedir conexões não autorizadas.

## Tecnologias e conceitos utilizados

- Cisco Packet Tracer
- VLAN
- Trunk 802.1Q
- IPv4 e subnetting
- DHCP
- ACL
- SSH
- Port Security
- STP e BPDU Guard
- Segurança e segmentação de redes

## Como abrir o projeto

1. Instale o [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Baixe ou clone este repositório.
3. Abra o arquivo `Rede-Corporativa.pkt` no Packet Tracer.
4. Utilize o modo **Simulation** para acompanhar o tráfego entre os dispositivos.
5. Faça testes de conectividade com `ping` e verifique as restrições configuradas entre as redes.

## Testes sugeridos

- Confirmar se os computadores recebem endereço IP automaticamente;
- Testar a comunicação entre dispositivos da mesma VLAN;
- Verificar o roteamento permitido entre os setores;
- Confirmar o bloqueio da rede de visitantes aos setores internos;
- Testar o acesso aos servidores;
- Verificar o acesso remoto aos equipamentos por SSH;
- Conferir o funcionamento do Port Security e do BPDU Guard.

## Estrutura sugerida do repositório

```text
rede-corporativa-packet-tracer/
├── README.md
├── Rede-Corporativa.pkt
└── imagens/
    └── topologia.png
```

## Aprendizados

Durante o desenvolvimento deste projeto, pratiquei conceitos importantes de redes de computadores, como criação de VLANs, endereçamento IP, roteamento, configuração de serviços, controle de acesso e proteção de switches. O projeto também me ajudou a entender como a segmentação pode melhorar a organização e a segurança de uma rede corporativa.

## Autor

Desenvolvido por **Caio Silveira** como projeto de estudo em Redes de Computadores e Cibersegurança.

