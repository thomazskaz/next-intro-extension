# Política de Privacidade - Auto Skip Intro

## Coleta de Dados

Esta extensão **NÃO coleta, armazena ou transmite** nenhum dado pessoal dos usuários.

## Permissões Utilizadas

### activeTab

- **Propósito**: Permite que a extensão funcione apenas na aba ativa quando você está assistindo vídeos
- **Justificativa**: Necessária para detectar e clicar nos botões de "pular intro" nas páginas de streaming
- **Uso**: Acessa o DOM da página apenas para encontrar botões específicos

### storage

- **Propósito**: Salva apenas uma configuração simples: se a extensão está ativada ou desativada
- **Justificativa**: Permite que suas preferências sejam mantidas entre sessões do navegador
- **Uso**: Armazena localmente apenas um valor booleano (true/false) para o estado ativo/inativo

### host_permissions (Sites de Streaming)

- **Propósito**: Permite que a extensão funcione em plataformas de streaming específicas
- **Justificativa**: Necessário para detectar botões de "pular intro" apenas nos sites suportados
- **Sites**: Netflix, Disney+, Prime Video, YouTube, Crunchyroll, Hulu, Paramount+, HBO Max, Apple TV+, Globoplay
- **Uso**: Injeta script apenas para detectar elementos de interface dos players de vídeo

## Código Remoto

Esta extensão **NÃO utiliza código remoto**. Todo o código é incluído localmente no pacote da extensão.

## Único Propósito

O único propósito desta extensão é automatizar o clique em botões de "pular intro", "pular anúncios" e similares em plataformas de streaming, melhorando a experiência do usuário ao assistir conteúdo.

## Funcionalidade

- Monitora páginas de streaming em busca de botões de pular
- Clica automaticamente nesses botões quando detectados
- Permite ao usuário ativar/desativar a funcionalidade
- Funciona completamente offline após a instalação

## Transparência

- Código aberto disponível para auditoria
- Logs detalhados no console do navegador para debugging
- Nenhuma comunicação com servidores externos
- Nenhuma coleta de dados de navegação ou pessoais

## Contato

Para questões sobre privacidade: [seu-email@example.com]

---

_Última atualização: Setembro 2025_
