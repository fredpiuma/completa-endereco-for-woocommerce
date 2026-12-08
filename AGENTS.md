# Completa Endereço (completa-endereco-for-woocommerce)

Plugin WordPress/WooCommerce que preenche o endereço no checkout a partir do CEP (ViaCEP, com fallback para OpenCEP). Arquivo principal: `completa-endereco.php` (não renomear: desativaria o plugin onde já está instalado). Branch padrão: `main`.

## Versões e releases

Toda melhoria ou correção entregue vira uma versão nova publicada no GitHub. Não termine a tarefa sem o release.

1. Escolha a versão (SemVer): correção → `X.Y.Z+1`; recurso novo ou melhoria → `X.Y+1.0`; quebra de compatibilidade → `X+1.0.0`.
2. Atualize a versão em todos estes lugares: cabeçalho `Version:` de `completa-endereco.php` e `Stable tag` do `README.txt` (acrescente também a entrada no `== Changelog ==` do `README.txt`). O workflow recusa o release se esses dois não baterem com a tag.
3. Acrescente a entrada `## [X.Y.Z] - AAAA-MM-DD` no topo do `CHANGELOG.md`, em português, dizendo o que mudou para quem usa o plugin.
4. Confira `php -l` nos arquivos PHP alterados. Atenção: `completa-endereco.php` usa CRLF; mantenha o padrão.
5. Commit, push da `main`, e crie o release com as notas tiradas do CHANGELOG:
   `gh release create vX.Y.Z --title "Completa Endereço X.Y.Z" --notes-file <notas.md> --latest`
   (não anexe arquivos: o workflow `.github/workflows/release.yml` gera e anexa `completa-endereco-for-woocommerce.zip` e `completa-endereco-for-woocommerce-X.Y.Z.zip`).
6. Acompanhe o workflow: `gh run list --workflow release.yml -L 1` e `gh run watch <id> --exit-status`.
7. Confirme: `gh release view vX.Y.Z --json assets -q '.assets[].name'` lista os dois zips, e
   `curl -sIL -o /dev/null -w "%{http_code}" https://github.com/fredpiuma/completa-endereco-for-woocommerce/releases/latest/download/completa-endereco-for-woocommerce.zip` responde `200`.
8. Se o workflow falhar por erro no próprio workflow: corrija na `main` e recrie release e tag
   (`gh release delete vX.Y.Z --yes --cleanup-tag` + `gh release create`), porque o workflow usa o código da tag.
