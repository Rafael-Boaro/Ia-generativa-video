# O Futuro do Estudo: Avatar CGI e Produtividade com IA

Experimento audiovisual educacional curto desenvolvido para o laboratório **"Natty or Not"** da DIO, encadeando roteirização com LLM, geração de avatar fotorrealista por IA e animação vocal com sincronização labial (*lip-sync*).

## Contexto e Problema

O laboratório "Natty or Not" propõe explorar na prática como ferramentas generativas multimodais (texto, imagem e áudio/vídeo) podem ser encadeadas para produzir conteúdo educacional curto sem estúdio de gravação ou modelagem 3D manual.

## Solução Proposta

O fluxo de produção foi dividido em três etapas sequenciais:

```text
1. Roteirização (LLM)
   -> 2. Geração do avatar estático fotorrealista (IA de imagem)
   -> 3. Voz sintética e sincronização labial (ferramenta de animação/lip-sync)
   -> 4. Artefato final em vídeo vertical (ia_generativa.mp4)
```

1. **Concepção e roteiro:** mensagem curta voltada a estudantes de tecnologia: *"A inteligência artificial facilita sua vida. Ela resume artigos e cria cronogramas. É o seu assistente 24 horas. Estude de forma mais inteligente."*
2. **Geração visual do avatar:** prompt voltado a realismo fotográfico, textura de pele, iluminação suave e expressão acolhedora.
3. **Animação e sincronização labial:** combinação da imagem gerada com narração sintética, produzindo movimentos labiais, piscadas e microexpressões.

## Etapas e Modalidades Utilizadas

| Etapa de Produção | Modalidade de IA | Papel no Experimento |
|---|---|---|
| Roteirização | LLM (geração de texto) | Síntese do roteiro educacional curto |
| Geração do avatar | IA generativa de imagem | Criação do personagem digital fotorrealista |
| Voz e animação | Síntese de voz e lip-sync | Narração e sincronização facial do vídeo final |

## Resultados e Acesso

- **Arquivo de vídeo produzido (2,5 MB, formato vertical):** [`ia_generativa.mp4`](./ia_generativa.mp4)

## Decisões Técnicas e Limitações Conhecidas

- **Encadeamento multimodal:** demonstrou na prática como saídas de texto, imagem e áudio se conectam para gerar um artefato final coerente em poucos minutos.
- **Limitações conhecidas:**
  - Repositório contém apenas o vídeo final (`ia_generativa.mp4`) e esta documentação (sem código executável).
  - Os nomes exatos das plataformas de geração de imagem/voz/lip-sync e o prompt literal usado na geração do avatar não foram registrados nos arquivos originais do experimento, limitando a reprodução exata passo a passo.
  - O GitHub não renderiza links relativos de `.mp4` em player inline diretamente no Markdown (o link acima abre a visualização/download do arquivo no repositório).
