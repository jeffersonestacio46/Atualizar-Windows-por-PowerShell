# Atualizar-Windows-por-PowerShell
Esse repositorio é focado em ajudar proficionais de TI, que querem apenas automatizar o processo de atualização do Windows, sem a necessidade de baixar programas de terceiros.

## 1. Modificação da Política de Execução de Scripts
```powershell
Set-ExecutionPolicy RemoteSigned -Force
```
O comando `"Set-ExecutionPolicy RemoteSigned -Force"` Modifica a diretiva de segurança global do PowerShell para permitir a execução de scripts locais e comandos homologados sem interrupções. Funciona como uma etapa preemptiva para mitigar as restrições nativas do sistema e liberar a injeção de novas ferramentas

## 2. Requisição do Pacote de Update Oficial Microsoft 
```powershell
Install-Module -Name PSWindowsUpdate -Force
```
O comando `"Install-Module -Name PSWindowsUpdate -Force"` Realiza a requisição e a implantação automatizada do pacote PSWindowsUpdate a partir do repositório oficial. Estende os recursos nativos do terminal, introduzindo novos cmdlets para a gerência avançada de correções

## 3. Automatização de Aplicação da atualização de pacotes
```powershell
Get-WUInstall -MicrosoftUpdate -Driver -AcceptAll -AutoReboot
```
O comando `"Get-WUInstall -MicrosoftUpdate -Driver -AcceptAll -AutoReboot"` Dispara o ciclo automatizado de auditoria e aplicação de patches, abrangendo drivers e o ecossistema Microsoft. O comando elimina a necessidade de interação humana ao aceitar licenças e gerenciar a reinicialização do hardware
