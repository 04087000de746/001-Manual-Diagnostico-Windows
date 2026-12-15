# Manual de Diagnóstico de Problemas do Windows

## Sobre o projeto

Projeto de estudo voltado ao desenvolvimento de
conhecimentos em Suporte Técnico N1 e diagnóstico
de problemas no sistema operacional Windows.

## Protocolos

- 01 Manutenção Computador
- 02 Conectividade Internet
- 03 Inicialização Windows
- 04 Instalação de Programas
- 05 Problemas de Impressora
- 06 Arquivos e Permissões

## Ferramentas utilizadas

- Windows 10/11
- CMD & PowerShell
- Gerenciador de Tarefas
- Visualizador de Eventos


## Conteúdo

1. Computador com lentidão ou travando.
    
- [ ] "Verificar Armazenamento" </> PS:
      get-volume
 
- [ ] "Investigar Processos" </> PS:
      get-process | sort-object CPU -descending | select-objetct -first 10
 
- [ ] "Verificar Integridade do Windowns" </> CMD:
      DISM /Online /Cleanup-Image /RestoreHealth
      sfc /scannow
 
2. Problemas de conectividade.
 
- [ ] "Consultar Configurações de Rede" </> CMD:
      ipconfig /all
 
- [ ] "Testar a conectividade" </> CMD:
      ping 127.0.0.1
 
- [ ] "Verificar a Pilha TCP/IP Local" </> CMD:
      ping [IP_DO_GATEWAY]
      ping google.com
 
- [ ] "Investigar DNS" </> CMD:
      nslookup google.com
 
- [ ] "Investigar a Rota" </> CMD:
      tracert google.com
 
- [ ] "Aplicar Correções"
      ipconfig /release
      ipconfig /renew
 
- [ ] "Pesquisa e Limpeza de Cache DNS" </> CMD:
      ipconfig/ displaydns
      ipconfig/ flushdns
    

3. Problemas de inicialização.
4. Problemas de instalação de programas.
5. Problemas com driver de impressoras.
6. Arquivos, armazenamento e permissões.
