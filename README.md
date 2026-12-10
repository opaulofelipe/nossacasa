# Nossa Casa

Hub privado do casal. Primeiro módulo: lista de mercado. O site está em `site/`; o projeto Firebase deve ser independente dos jogos. Não publique nenhuma credencial administrativa neste repositório.

## 1. Criar o Firebase (uma vez)

1. Abra https://console.firebase.google.com/ e crie um projeto novo, com nome Nossa Casa (o ID global será único; não precisa habilitar Google Analytics).
2. Na visão geral do projeto, clique no ícone Web `</>`, registre um aplicativo web chamado Nossa Casa e copie o objeto `firebaseConfig`. Não é necessário ativar Firebase Hosting.
3. Substitua o objeto vazio em `site/firebase-config.js` pelos dados exibidos pelo console. Preserve `export const firebaseConfig =`.
4. Em Authentication > Sign-in method, habilite Google e selecione o e-mail de suporte solicitado.
5. Em Firestore Database, crie o banco de dados padrão (Standard, modo produção). Escolha a região conscientemente (São Paulo, se disponível). A localização não é alterável depois da criação.
6. Em Firestore > Regras, substitua tudo pelo conteúdo de `firestore.rules` e clique em Publicar. As regras bloqueiam acesso por padrão; a autorização será feita pelo console.

## 2. Publicar no GitHub Pages

1. Crie um repositório novo `nossacasa` no GitHub (público se estiver usando Pages no GitHub Free). O código é público, mas os registros do Firestore são privados pelas regras. Nunca armazene dados de compras ou chaves de serviço no repositório.
2. Envie TODOS os arquivos deste pacote mantendo as pastas, inclusive a pasta oculta `.github/workflows`. A branch deve ser `main`.
3. Abra Settings > Pages > Build and deployment > Source e selecione GitHub Actions.
4. Abra Actions > Publicar Nossa Casa > Run workflow, selecione `main` e clique em Run workflow (ou faça um push após habilitar Pages).
5. Abra a URL publicada, normalmente `https://SEU-USUARIO.github.io/nossacasa/`.
6. No Firebase, Authentication > Settings > Authorized domains, adicione `SEU-USUARIO.github.io` (apenas o domínio, sem protocolo nem caminho).

## 3. Autorizar exclusivamente duas pessoas

1. Cada pessoa entra no site com sua conta Google. A tela ficará aguardando autorização e mostrará o UID; isso é esperado.
2. No console Firebase, Authentication > Users, confira as duas contas Google e seus UIDs. Use somente os UIDs das contas de vocês.
3. Em Firestore Database > Dados, clique em Iniciar coleção, ID `households`. Crie o documento `casa`, com campo `name` (string) = `Nossa Casa`.
4. Abra o documento `casa`, clique em Iniciar coleção, ID `members`.
5. Crie um documento cujo ID é exatamente o UID da primeira pessoa e adicione o campo `active` (tipo boolean, valor true). Repita para a segunda pessoa, com o UID dela. Não use o e-mail como ID.
6. Voltem ao site. O acesso deverá ser liberado automaticamente, ou usem Verificar acesso novamente. Para revogar uma conta, altere `active` para false no console.
7. Testem em dois dispositivos: adicionar um produto, editar seu nome, marcar comprado, desmarcar, excluir e confirmar a atualização em ambos. Testem também uma conta não autorizada (deve ficar bloqueada). O app não cria autorizações sozinho.

## 4. Testar antes da configuração

No endereço do site, acrescente `?demo=1` (antes do #, se houver). A demonstração inicia com uma lista vazia e usa apenas localStorage no navegador. Nunca sincroniza com o Firebase. Para testar localmente, abra um terminal na raiz do pacote e rode `python3 -m http.server 8080 --directory site`, depois abra `http://localhost:8080/?demo=1`.

## 5. Instalação iPhone

Abra o site no Safari > Compartilhar > Adicionar à Tela de Início. A primeira autenticação deve ser testada no Safari; se o modo instalado bloquear o pop-up de login, tente pelo navegador. O login em modo instalado depende do comportamento da versão do iOS; não foi validado em dispositivos físicos.

## 6. Atualizações

Alterações em `site/` na branch main disparam publicação pelo GitHub Actions. Regras do Firestore são publicadas separadamente. A edição de itens exige a publicação da versão atualizada de `firestore.rules` no projeto Nossa Casa (permite alterar `name`, preservando os metadados de criação). Para evitar vincular credenciais administrativas automaticamente a um repositório público, este pacote não inclui deploy automático de regras com credenciais. Se desejar automatizar regras, configure identidade de implantação de privilégios mínimos e workflow protegido ou use localmente `firebase deploy --only firestore:rules --project ID_DO_NOVO_PROJETO` após `firebase login`. Não reutilize a identidade/projeto dos jogos sem revisar permissões.

## Dados e limites

- Lista: `households/casa/marketItems/{id}`; membros: `households/casa/members/{uid}`. Outros módulos permanecem bloqueados até terem regras específicas.
- Cada item contém apenas nome, estado de conclusão e metadados técnicos de autoria e data. Ambos podem editar o nome, marcar, desmarcar ou excluir permanentemente qualquer item. Não há categorias, preços ou histórico de compras.
- Esta versão substitui o esquema anterior; se já houver documentos criados na versão anterior, será necessário migrá-los antes de utilizar a nova lista.
- Firebase usa `onSnapshot` para sincronização. A alteração simultânea do mesmo item segue a última gravação aceita. A interface indica gravações pendentes. Não há garantia de funcionamento offline após fechar a página; o service worker guarda apenas arquivos estáticos.
- Não foram fornecidos projeto, domínio ou UIDs reais. A sincronização e as regras devem ser validadas no projeto novo antes do uso real.
