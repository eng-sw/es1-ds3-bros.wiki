# CdU001 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|1.0||

![diagrama de casos de uso](https://uploaddeimagens.com.br/images/001/605/945/original/Capturar.PNG?1536622126)
**Nome**: Comentar Postagem.<br>
**Resumo**: esse caso de uso permite que o usuário comente uma postagem que ele esteja visualizando, apos comentar uma notificação por e-mail sera mandado ao dono da postagem.  
**Tipo**: Concreto.  
**Atores**:  
 - *Primário*: usuário e administrador.  
 - *Secundário*: Não possui ator secundário.

## Fluxo Principal de Eventos:
P1. O ator entra no site e faz o login.<br> 
P2. O sistema verifica se o login é valido.<br>
P3. O ator pesquisa alguma publicação. <br> 
P4. O sistema verifica se a publicação é existente e mostra uma tela com a publicação e os comentários.<br>
P5. O ator faz um comentário.<br>
P6. O sistema envia automaticamente um e-mail para o dono da publicação.<br>

## Fluxos Alternativos:  

 Não possui fluxo alternativo.

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Usuário inexistente.   
E1.1. Caso o login não exista.   
E1.2. O sistema o retorna para a tela de login. 

### E2. Publicação inexistente.   
E2.1. Caso a publicação não exista.   
E2.2. O sistema o retorna para a tela de pesquisa.  

### E3. Visitante tentando comentar.   
E3.1. Caso o usuário não estiver logado.   
E3.2. O sistema o retorna para a tela de login.