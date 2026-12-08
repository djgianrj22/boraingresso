# BORA TICKETS — Demo completa (Vercel)

Site único e estático: marketplace, checkout simulado, ingressos com QR Code, painel do produtor,
portaria com leitor de QR (câmera) e painel admin. Sem servidor: os dados ficam no navegador (localStorage).

## Publicar na Vercel
1. Suba todos os arquivos desta pasta (`index.html`, `logo.png`, `vercel.json`, `README.md`) para um repositório novo no GitHub, na raiz.
2. Na Vercel: **Add New → Project**, escolha o repositório.
3. Root Directory: `./` (padrão). Framework Preset: **Other**. Sem build. **Deploy**.

## Acessos de demonstração (tela Entrar, botões de um toque)
- Admin: admin@bora.demo / admin123
- Produtor: produtor@bora.demo / produtor123
- Portaria: portaria@bora.demo / portaria123
- Comprador: comprador@bora.demo / comprador123

## Roteiro de teste
1. Entre como **Produtor** → Novo evento → crie com 2 lotes → fica "Aguardando aprovação".
2. Entre como **Admin** → Eventos → Aprovar. Em Taxas, ajuste a taxa. Veja o Dashboard.
3. Entre como **Comprador** → escolha o evento → ingressos → Continuar → Simular pagamento → Meus ingressos (QR).
4. Entre como **Portaria** → escolha o evento → Abrir câmera e aponte para o QR (ou digite o código).
   Ler o mesmo QR de novo mostra "Já utilizado".

## Testar a câmera com dois aparelhos
Compre o ingresso no computador e abra a Portaria no celular (HTTPS da Vercel libera a câmera).
O celular não tem os dados do computador, então ele faz **leitura autônoma**: valida o QR pela assinatura
embutida e passa a recusar repetição naquele aparelho. Na plataforma real, a API central faz essa checagem.

## Limites da demo
- Dados só no navegador em que foram criados (outro aparelho começa com os dados de exemplo).
- Senhas em texto simples e pagamento simulado: nada disso é seguro nem real.
- A plataforma real (API, banco, Pix/cartão por webhook) está no pacote `bora-tickets-fase1`.
