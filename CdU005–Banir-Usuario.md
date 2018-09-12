### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

![diagrama de casos de uso](https://image.ibb.co/bAwQjp/Captura04.png)<br>
**Nome**: Banir Usuario<br>
**Resumo**: Esse caso de uso bani um usuário caso o administrador veja algo improprio
**Tipo**: Concreto.  
**Atores**:  
 - *Primário*: Administrador 
 - *Secundário*: Não possui

## Fluxo Principal de Eventos:
P1. O Adm é notificado que há conteúdo improprio por um usuário<br> 
P2. O Adm verifica o conteudo<br>
P3. O Adm <br> 
P4. O sistema apresenta a tela para postar midias<br>
P5. O ator escolhe a opção postar vídeo<br>
P6. O sistema pede para que o usuário coloque o arquivo de vídeo<br>
P8. O ator insere um arquivo de vídeo.<br>
P9. O sistema verifica se o arquivo é valido.<br>
P10. O sistema retorna uma mensagem<br>
P11. O caso de uso se encerra.<br>

## Fluxos Alternativos:  
### A1. Cancelar Postagem
A1.1 A qualquer momento entre P5 e P8 o usuário pode cancelar a postagem de vídeo.<br>
A1.2 O sistema solicita confirmação do cancelamento.<br> 
A1.3 O usuário confirma.<br>
A1.4 O caso de uso encerra.<br>  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Usuário inexistente. <br>  
E1.1. Caso o login não exista em P2.<br>
E1.2. O sistema o retorna para a tela de login.<br> 

### E2. Publicação Impropria.<br>   
E2.1. Em P9 o sistema identifica que o aquivo é impropria.  
E2.2. O sistema bani o usuário.<br>
E2.3 O caso de uso se encerra. <br> 

