# ⚡ Completa Endereço - WooCommerce Autocomplete Address

[![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)](#)
[![WooCommerce](https://img.shields.io/badge/WooCommerce-96588A?style=for-the-badge&logo=woocommerce&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-GPL_2.0-blue?style=for-the-badge)](#)

O **Completa Endereço** é um plugin leve e eficiente para WordPress/WooCommerce que preenche automaticamente os campos de endereço no checkout com base no CEP digitado pelo usuário. Ele consome a API pública do **ViaCEP** de forma primária e conta com um sistema inteligente de *fallback* automático para a API **OpenCEP** caso o serviço principal sofra oscilações ou fique temporariamente fora do ar.

> [!NOTE]
> Este projeto é um *fork* aprimorado do plugin original AutoCEP (por Wanderson Cesar - TESW), atualizado e otimizado para utilizar o ViaCEP como fonte de dados primária e OpenCEP como contingência.

---

## ✨ Funcionalidades

- 🚀 **Preenchimento Instantâneo:** Busca o endereço via requisição assíncrona assim que um CEP válido de 8 dígitos é digitado.
- 📦 **Sem Bloqueios:** Executado de forma segura com validação de `nonce` e sanitização dos campos contra ataques.
- 🎨 **Experiência Visual Suave:** Adiciona feedback de carregamento (*loading overlay*) integrado ao checkout do WooCommerce enquanto a busca é realizada.
- 🔗 **Ampla Compatibilidade:** Funciona nativamente com checkouts de terceiros renomados.

---

## 🛠️ Compatibilidade

Testado e compatível com as principais soluções de checkout do mercado:
* **WooCommerce (Checkout Padrão)**
* **Fluid Checkout**
* **CartFlows**

---

## 📥 Instalação

**[Baixar o plugin (zip da última versão)](https://github.com/fredpiuma/completa-endereco-for-woocommerce/releases/latest/download/completa-endereco-for-woocommerce.zip)**

Esse zip tem só os arquivos do plugin. Não use o "Source code (zip)" do GitHub para instalar: ele traz arquivos de desenvolvimento e a pasta fica com o nome errado.

### Pelo painel do WordPress

1. Baixe o zip pelo link acima.
2. Em **Plugins → Adicionar novo → Enviar plugin**, escolha o arquivo e clique em **Instalar agora**.
3. Ative o **Completa Endereço**.

Para atualizar, envie o zip da versão nova da mesma forma e confirme a substituição da versão instalada.

### Pelo WP-CLI

```bash
wp plugin install https://github.com/fredpiuma/completa-endereco-for-woocommerce/releases/latest/download/completa-endereco-for-woocommerce.zip --force --activate
```

O mesmo comando instala e atualiza: o `--force` substitui a versão instalada pela última, já que o plugin não tem atualização automática pelo painel.

Requer WordPress 5.0+, PHP 7.0+ e WooCommerce.

### Lançar uma versão

Veja a seção "Versões e releases" do [AGENTS.md](AGENTS.md). O histórico está no [CHANGELOG.md](CHANGELOG.md).

---

## 📖 Como Funciona?

O plugin monitora os campos de CEP (`billing_postcode` e `shipping_postcode`). Quando o usuário insere exatamente 8 dígitos numéricos:
1. O script local realiza o disparo AJAX para o endpoint administrativo do WordPress de forma segura.
2. O servidor efetua uma requisição otimizada (via `wp_remote_get` com timeout de 20s) à API ViaCEP:
   `https://viacep.com.br/ws/{cep}/json/`
3. Os dados de `logradouro`, `bairro`, `localidade` (cidade) e `uf` (estado) são devolvidos e os campos do checkout são preenchidos automaticamente.

---

## ⚖️ Licença

Este plugin é distribuído sob a licença **GPLv2 ou posterior**. Sinta-se livre para usar, estudar, modificar e compartilhar.

---

### Precisa de uma solução sob medida para a sua loja?

Desenvolvo plugins, integrações e melhorias para WordPress e WooCommerce, do checkout ao pós-venda. Me conte o que você precisa e vamos encontrar o melhor caminho para o seu projeto.

**Frederico de Castro** · Senior Web Developer & Software Architect

[![Fale comigo no WhatsApp](https://img.shields.io/badge/Fale_comigo_no_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5511914636944)
[![E-mail](https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contato@fredericodecastro.com.br)
[![Site](https://img.shields.io/badge/Site-1F2937?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.fredericodecastro.com.br/links/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/fredericodecastro/)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/fredericomdecastro)
