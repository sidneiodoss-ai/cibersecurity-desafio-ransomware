# Simulação de Ransomware com Python

Este repositório documenta o desafio prático da formação em Cibersegurança da **DIO**, demonstrando o funcionamento da criptografia simétrica em arquivos utilizando **Python** e a biblioteca `pyaes` em ambiente controlado.

> **Aviso Legal:** Projeto desenvolvido exclusivamente para fins educacionais e de estudo sobre segurança defensiva.

## Estrutura do Projeto
* `teste.txt`: Arquivo de texto utilizado como alvo no laboratório.
* `encrypter.py`: Script responsável por ler o arquivo original, removê-lo e gerar uma versão cifrada com algoritmo AES (modo CTR).
* `decrypter.py`: Script de recuperação que utiliza a chave simétrica para restaurar o conteúdo original do arquivo.

## Como Executar em Ambiente de Teste
1. Instale a dependência necessária no terminal (Kali Linux ou ambiente virtual):
   ```bash
   pip install pyaes
   ```
2. Execute o script de criptografia:
   ```bash
   python3 encrypter.py
   ```
3. Execute o script de descriptografia para restaurar o arquivo:
   ```bash
   python3 decrypter.py
   ```

## Medidas de Prevenção e Mitigação
* **Backups Offline e Imutáveis (Regra 3-2-1):** Garante a recuperação dos dados sem depender de chaves de terceiros.
* **Princípio do Menor Privilégio:** Limita o alcance de processos não autorizados no sistema de arquivos.
* **Atualizações e EDR:** Mantém sistemas corrigidos contra falhas conhecidas e detecta alterações em massa de arquivos em tempo real.
