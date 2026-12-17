# Infraestrutura como Código: provisionamento de um servidor web Apache

Script em Bash utilizado em aula (projeto DIO) para preparar automaticamente um servidor web e publicar um site de exemplo.

## O que o script faz

1. Atualiza a lista de pacotes e os pacotes instalados.
2. Instala o `apache2` e o `unzip`.
3. Baixa em `/tmp` o site de exemplo do repositório [denilsonbonatti/linux-site-dio](https://github.com/denilsonbonatti/linux-site-dio).
4. Descompacta o arquivo e copia o conteúdo para `/var/www/html`.

## Pré-requisitos

- Distribuição baseada em Debian (Debian, Ubuntu etc.)
- Privilégios de root
- Acesso à internet
- `wget` instalado

## Como executar

```bash
git clone https://github.com/joaotorresanTI/projeto2-dio-infraestrutura-como-codigo.git
cd projeto2-dio-infraestrutura-como-codigo
chmod +x script2.sh
sudo ./script2.sh
```

## Como conferir o resultado

```bash
systemctl status apache2
ip a
```

Depois, acesse `http://IP_DO_SERVIDOR` no navegador.

## Atenção

- **Use em ambiente de laboratório.** O script atualiza todos os pacotes do sistema sem pedir confirmação.
- O conteúdo existente em `/var/www/html` com o mesmo nome é sobrescrito, inclusive o `index.html` padrão do Apache.
- O script foi feito para uma máquina limpa. Em uma segunda execução, o `wget` salva o novo download com outro nome (`main.zip.1`) e o `unzip` pergunta se deve sobrescrever os arquivos.

## Possíveis melhorias

- Adicionar `set -e` para interromper o script quando um comando falhar.
- Usar `wget -O main.zip` e `unzip -o` para permitir novas execuções.
- Instalar o `wget` junto com os demais pacotes.

## Créditos

Site de exemplo: [denilsonbonatti/linux-site-dio](https://github.com/denilsonbonatti/linux-site-dio)

## Autor do script de aula

[João Vitor Torresan Encarnação](https://github.com/joaotorresanTI)
