# 🍺 Comanda — Mutum

Controle simples de cervejas para distribuidora. Um **link**, sem app, números
grandes (estilo contador de truco). Anota a cerveja por pessoa, soma o valor,
marca o horário e fecha a conta quando paga.

## Como funciona
- **Comandas**: adiciona a pessoa pelo nome, escolhe a cerveja e a quantidade (− / +).
  Cada toque já soma o valor e grava o horário. Para procurar alguém, use a busca.
- Toque no nome para ver tudo o que a pessoa pegou, o total e **Pagar/Fechar**.
- **Cervejas**: cadastra as cervejas e ajusta os preços.

## Passos para colocar no ar

### 1. Banco de dados (Supabase)
1. Entre no seu projeto Supabase.
2. Menu **SQL Editor → New query**.
3. Cole todo o conteúdo de `supabase/schema.sql` e clique **Run**.
4. Faça o mesmo com `supabase/multi-loja.sql` (login + isolamento entre lojas).
   **Sem esse segundo passo o banco fica trancado de propósito** e o app não
   enxerga nada — o `schema.sql` cria as tabelas, mas não libera o acesso.
5. Depois, só os módulos que o cliente contratou: `estoque.sql`,
   `caixa-turno.sql`, `perdas.sql`, `conta-dividida.sql`, `forma-pagamento.sql`,
   `cozinha.sql`, `foto-produto.sql`.

### 2. Chaves
1. No Supabase: **Project Settings → API**.
2. Copie a **Project URL** e a chave **anon public**.
3. No projeto, abra o arquivo `.env` e cole:
   ```
   VITE_SUPABASE_URL=https://seu-projeto.supabase.co
   VITE_SUPABASE_ANON_KEY=sua-chave-anon
   ```

### 3. Rodar no seu PC (teste)
```
npm install
npm run dev
```
Abra o endereço que aparecer (ex: http://localhost:5173).

### 4. Publicar (Vercel = vira um link)
1. Suba este projeto no GitHub.
2. Na Vercel: **Add New → Project → Import** o repositório.
3. Em **Environment Variables**, adicione as mesmas duas chaves
   (`VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY`).
4. **Deploy**. A Vercel te dá o link final.

> Framework: Vite. Build: `npm run build`. Saída: `dist` (a Vercel detecta sozinha).

## 📄 TF — Relatório do mês pro contador

Aba **📄 TF**, só pro login de **dono** (o garçom não vê). Escolhe o mês e sai
em **PDF** (imprimir → salvar em PDF), **planilha** (CSV que o Excel abre) e
**resumo no WhatsApp**. Traz: vendido x recebido, recebido por forma de
pagamento, movimento dia a dia, produtos vendidos, compras de mercadoria
(entradas do Estoque), perdas e conferência da gaveta.

É relatório **gerencial**, não documento fiscal. Usa as mesmas contas do
Relatório (`calcularCaixa`), então os dois sempre batem.

### O que falta fazer (próximos passos)
- [ ] **Confirmar com o contador o que é o "TF"** e pedir um exemplo de um mês
      já enviado, pra deixar o relatório igualzinho ao que ele espera.
- [ ] Descobrir se a empresa é **MEI** ou **Simples Nacional**. Se for MEI, dá
      pra gerar o "Relatório Mensal das Receitas Brutas" no modelo oficial.
- [ ] Descobrir se a empresa **emite nota fiscal** hoje (outro sistema ou
      maquininha). Se precisar, o próximo passo é emitir **NFC-e** pelo app e
      mandar os **XML** pro contador todo mês. Projeto grande: precisa de
      certificado digital, integração com a SEFAZ do estado e um serviço pago.
- [ ] Ver se o estado exige **Sintegra / SPED** (muda de estado pra estado).
- [ ] Testar com dados reais: abrir o TF no site com o login de dono, salvar
      o PDF e abrir a planilha no Excel.
- [ ] (Opcional) Mandar o TF pro contador sozinho todo começo de mês (e-mail).
- [ ] (Opcional) Travar também o "desfazer fechamento" no Histórico quando já
      existir outra comanda aberta com o mesmo nome.
