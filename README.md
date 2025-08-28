# 🛡️ Anonimyzer v1.0

Aplicação portátil desenvolvida em Python para anonimização e desanonimização de dados sensíveis em documentos de texto (.txt, .docx, .xlsx, .csv).
Permite anonimizar (substituir/mascarar) e desanonimizar (restaurar) informações de forma automatizada com registro de auditoria (histórico completo das alterações realizadas). 

---

## ✅ Funcionalidades

- **Anonimização:** substitui automaticamente dados sensíveis por identificadores anônimos entre colchetes (ex: `[INICIAIS DO NOME_1]`, `[***.123.456-**]`, `[LOCALIZAÇÃO GOIANIA/GO_4]`, etc.), mantendo o contexto original do texto.
- **Desanonimização:** utiliza o log de auditoria para restaurar os dados originais anonimizados.  
  ⚠️ A restauração só é possível se os dados mascarados estiverem exatamente como registrados no log. Qualquer modificação impede a recuperação correta.
- Permite ao usuário selecionar quais entidades deseja anonimizar.
- Gera log de auditoria detalhado com todos os dados substituídos e seus respectivos identificadores.
- Interface gráfica (GUI) simples e intuitiva.
- Executável portátil, **não requer instalação**. (*Pode levar alguns segundos para abrir, é normal*).
- Funciona em ambiente Windows.

---

## 📦 Download e Uso

📌 O executável `.rar` estará disponível em breve neste repositório.

1. Baixe o arquivo `.rar` neste repositório.
2. Extraia o conteúdo com WinRAR ou 7-Zip.
3. Execute o arquivo `anonimyzer.exe`.
4. **Não altere a estrutura das pastas.** A pasta `internal` deve permanecer junto do executável.

---

## 📝 Observações

- Testado no Windows 10.
