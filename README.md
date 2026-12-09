# Lab 01 — Basic LAN

## 1. Overview

Construção e configuração de uma rede local utilizando Cisco Packet Tracer, com endereçamento IPv4 estático e validação da comunicação entre dispositivos.

## 2. Objectives

- Compreender a comunicação dentro de uma LAN.
- Configurar endereçamento IPv4.
- Configurar um gateway padrão.
- Entender o funcionamento básico de um switch.
- Investigar ARP e ICMP.
- Realizar testes de conectividade.

## 3. Network Topology

![Network Topology](./Topology/image-lab-01.png)

## 4. Equipment

- 1 Cisco Router
- 1 Cisco Switch
- 4 PCs
- Ethernet connections

## 5. IP Addressing

| Device | IP Address | Subnet Mask | Gateway |
|---|---|---|---|
| R1 | 192.168.10.1 | 255.255.255.0 | N/A |
| SW-01 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1|
| PC1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC3 | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |
| PC4 | 192.168.10.13 | 255.255.255.0 | 192.168.10.1 |

## 6. Implementation

Descrever a montagem, as conexões e as configurações realizadas.

## 7. Connectivity Tests

Registrar os testes executados e seus resultados.

## 8. ARP and ICMP Analysis

Explicar como os dispositivos descobriram os endereços MAC e como ocorreu a comunicação ICMP.

## 9. Troubleshooting

Documentar os problemas introduzidos, os sintomas observados, as hipóteses e as soluções.

## 10. Conclusion

Descrever o que foi aprendido e quais conceitos técnicos foram compreendidos.

## 11. Files

- Packet Tracer project (.pkt)
- Network topology
- Configuration files
- Evidence screenshots