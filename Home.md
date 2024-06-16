<table>
  <tr>
    <td>
      <img height="180" src="https://noticiasconcursos.com.br/wp-content/uploads/2018/09/ifma.jpg" alt="Logo do IFMA" />
    </td>
    <td>
      <table>
        <tr><td>Instituto Federal de Educação, Ciência e Tecnologia do Maranhão</td></tr>
        <tr><td>Curso: Ciência da Computação</td></tr>
        <tr><td>Turma: BCC-VII</td></tr>
        <tr><td>Disciplina: Redes de Computadores II</td></tr>
        <tr><td>Professor: <a href="https://github.com/agenteph">Paulo Henrique S. Barbosa</a></td></tr>
        <tr><td>Aluno: Adrian Mouzinho de Brito</td></tr>
        <tr><td>Matrícula: 20211BCC0008</td></tr>
      </table>
    </td>
  </tr>
</table>

# Tutorial de como implementar um servidor com Ubuntu Server 24.04 com VirtualBox

Bem-vindo ao guia completo de configuração de serviços essenciais no Ubuntu Server 24.04! Neste tutorial, vamos mostrar passo a passo como instalar e configurar seis serviços importantes que podem transformar seu servidor em uma poderosa ferramenta de rede. Vamos abordar os seguintes tópicos:

1. **Apache**: Um dos servidores web mais populares e robustos, que permitirá hospedar sites e aplicações web.
2. **ProFTPD**: Um servidor FTP seguro e configurável, perfeito para transferência de arquivos.
3. **BIND9**: O software de DNS (Domain Name System) líder de mercado, que resolverá nomes de domínio em endereços IP.
4. **Samba**: Um software de código aberto que permite o compartilhamento de arquivos e impressoras entre sistemas Linux e Windows.
5. **ISC DHCP Server**: Um servidor DHCP que gerencia a distribuição de endereços IP na rede, facilitando a administração da rede.
6. **Squid**: Um proxy de cache eficiente, que otimiza o uso da banda de internet e controla o acesso a recursos da web.

## Pré-requisitos

Antes de começarmos a configuração da máquina virtual para instalar o Ubuntu Server 24.04, é importante garantir que você atenda aos seguintes pré-requisitos:

#### Requisitos do Sistema

- **Processador**: Pelo menos 1 GHz ou melhor.
- **Memória do Sistema (RAM)**: No mínimo 1 GB.
- **Espaço em Disco Rígido**: Pelo menos 5 GB de espaço livre.
- **Mídia de Instalação**: Uma porta USB ou um drive de DVD para a mídia de instalação.

#### Software Necessário

- **VirtualBox**: Certifique-se de ter o VirtualBox instalado no seu sistema. Você pode baixar o VirtualBox a partir do [site oficial](https://www.virtualbox.org/).

#### Imagem ISO do Ubuntu Server

- **Ubuntu Server 24.04 ISO**: Baixe a imagem ISO do Ubuntu Server 24.04 a partir do [site oficial do Ubuntu](https://ubuntu.com/download/server).

## Configurações Recomendadas da Máquina Virtual

Para garantir que a instalação do Ubuntu Server 24.04 ocorra sem problemas, recomenda-se configurar a máquina virtual com as seguintes especificações:

- **Nome**: "Ubuntu Server 24.04"
- **Tipo**: Linux
- **Versão**: Ubuntu (64-bit)
- **Memória RAM**: 2048 MB (2 GB) para um desempenho mais fluido
- **Tamanho do Disco**: 10 GB (dinamicamente alocado)
- **Adaptadores de Rede**: Um adaptador em modo Rede Interna e um adaptador em modo Bridge.

Ao final deste tutorial, você terá um ambiente de servidor completo e funcional, capaz de atender diversas necessidades de rede. [Vamos começar](https://github.com/adrianmouzinho/ubuntu-server-tutorial/wiki/00.-Instala%C3%A7%C3%A3o)!