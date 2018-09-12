### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

![diagrama de casos de uso](https://uploaddeimagens.com.br/images/001/605/945/original/Capturar.PNG?1536622126)
**Nome**: Postar Video<br>
**Resumo**: esse caso de uso permite que o usuário poste um vídeo 
**Tipo**: Concreto.  
**Atores**:  
 - *Primário*: Usuário 
 - *Secundário*: Administrador 

## Fluxo Principal de Eventos:
P1. O ator entra no site e faz o login.<br> 
P2. O sistema verifica se o login é valido.<br>
P3. O ator entra na aba postar midia<br> 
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

### E1. Usuário inexistente.   
E1.1. Caso o login não exista em P2.   
E1.2. O sistema o retorna para a tela de login. 

### E2. Publicação inexistente.   
E2.1. Caso a publicação não exista.   
E2.2. O sistema o retorna para a tela de pesquisa.  

### E3. Visitante tentando comentar.   
E3.1. Caso o usuário não estiver logado.   
E3.2. O sistema o retorna para a tela de login.