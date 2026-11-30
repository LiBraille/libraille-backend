# LiBraille Backend API

API web do **LiBraille** construída com **FastAPI** e **Uvicorn**, responsável por receber arquivos `.txt` e `.epub` enviados pela interface web, acionar o motor **Tradutor-Libraille** (instalado diretamente do repositório no GitHub) e devolver a tradução em Braille Unicode e os bytes binários (`.bin`) para o fluxo da aplicação.

---

## Visão Geral e Papel na Arquitetura

Na arquitetura do **LiBraille**, os projetos ficam separados para manter responsabilidades claras:

- **`Tradutor-Libraille`**: Motor de tradução em Python empacotado como biblioteca instalável via GitHub (sem rotas HTTP ou servidor web).
- **`libraille-backend` (este repositório)**: Camada de API web que expõe o endpoint de conversão (`POST /traduzir`), gerencia arquivos temporários apenas durante o processamento e retorna o resultado ao frontend.
- **`libraille-frontend`**: Interface web em React que envia os arquivos do usuário e apresenta o status e os controles da sessão.

### Por que o tradutor virou pacote externo instalado via GitHub?

Manter o `Tradutor-Libraille` como biblioteca Python separada e instalada via `pip` (apontando para o repositório no GitHub) evita misturar regras de tradução Braille com rotas HTTP, facilita reutilizar o motor em testes ou na CLI e permite atualizar a lógica de tradução de forma independente.

### Como funciona o fluxo de conversão hoje (`POST /traduzir`)

1. O frontend envia o arquivo (`.txt` ou `.epub`) via `multipart/form-data` no campo `arquivo` (com parâmetro opcional `tabela`, padrão `ptbr`).
2. O backend valida a extensão e o conteúdo, grava um arquivo temporário em disco apenas durante a execução e chama `traduzir_arquivo(...)` do pacote `tradutor_libraille`.
3. O arquivo temporário é removido no bloco `finally` logo após o processamento.
4. A API responde com JSON contendo metadados (`nome_arquivo_original`, `nome_arquivo_binario`, `total_blocos`, `total_caracteres_braille`), a prévia em caracteres Braille Unicode (`texto_braille`) e o conteúdo binário em Base64 (`binario_base64`).

---

## Como Rodar Localmente

### Pré-requisitos

- Python 3.10+
- Git (necessário para instalar a dependência `tradutor-libraille` via GitHub)

### Passo a passo

1. Crie um ambiente virtual na pasta do projeto:

   ```bash
   python -m venv .venv
   ```

2. Ative o ambiente virtual:

   - Windows (PowerShell):

     ```powershell
     .\.venv\Scripts\Activate.ps1
     ```

   - Linux / macOS:

     ```bash
     source .venv/bin/activate
     ```

3. Instale as dependências (incluindo o `Tradutor-Libraille` do GitHub):

   ```bash
   pip install -r requirements.txt
   ```

4. Inicie o servidor da API:

   ```bash
   uvicorn main:app --reload
   ```

5. Acesse a documentação interativa em `[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)` para testar o endpoint `POST /traduzir`.

---

## Arquitetura de Banco de Dados e Persistência (Supabase)

### 1. Decisão Arquitetural: Por que o banco não está conectado no MVP?

A camada de dados do **LiBraille** foi modelada, estruturada e validada no **Supabase (PostgreSQL em nuvem)**, hospedado na região da América do Norte (Canadá). Contudo, para a apresentação do **MVP no Demo Day**, optamos por manter a aplicação em modo de demonstração isolado, sem conexão ativa com o banco de dados em tempo real.

Essa decisão técnica baseia-se em três pilares:

- **Confiabilidade na demonstração ao vivo:** Elimina qualquer risco de falha de rede, instabilidade de Wi-Fi no auditório ou latência de API externa durante o pitch.
- **Foco no núcleo tecnológico do MVP:** Com prazo reduzido para a entrega, a equipe priorizou a estabilidade da conversão Braille em tempo real e a comunicação serial via USB com o microcontrolador ESP32-C3, sem adicionar complexidade de gateways de pagamento ou regras fiscais.
- **Prontidão para produção:** Toda a estrutura relacional, índices de performance e políticas de segurança (RLS) já estão implementados e testados no ambiente do Supabase para a etapa de integração.

---

### 2. Modelagem Relacional

O esquema foi estruturado em três entidades essenciais para refletir o fluxo real de aquisição, doação e ativação de hardware:

- **`usuarios`:** Tabela de perfil vinculada na proporção `1:1` ao serviço nativo `auth.users` do Supabase via chave primária `UUID` (`ON DELETE CASCADE`). Armazena apenas nome completo, e-mail e telefone. As senhas ficam protegidas com *hash* criptográfico exclusivamente na camada de autenticação.
- **`pedidos`:** Registra solicitações de compra e doação de dispositivos, com relacionamento `(0,n)` junto a `usuarios`. Uma regra de integridade no próprio banco (`chk_endereco_compra`) exige endereço completo (`cep`, `rua`, `numero`, `cidade` e `uf`) apenas quando `tipo_pedido = 'compra'`, o que permite doações identificadas ou anônimas sem coleta desnecessária de endereço.
- **`dispositivos`:** Representa cada unidade física gerada a partir de um pedido (`1:N`) e vinculada ao titular após a ativação. Armazena o código de ativação (`XXXX-XXXX`), o número de série do hardware, o modelo e o registro temporal de ativação.

---

### 3. Privacidade e Conformidade com a LGPD

Em alinhamento com a **Lei Geral de Proteção de Dados (Lei nº 13.709/2018)** e o princípio de minimização de dados:

- **Zero retenção de livros e documentos:** Nenhum arquivo enviado pelo usuário é salvo no banco de dados. Como o upload ocorre de forma automática sem curadoria prévia, essa medida evita o armazenamento indevido de obras protegidas por direitos autorais (DRM) ou documentos com dados pessoais de terceiros.
- **Processamento volátil na sessão:** A leitura do arquivo e a conversão para a matriz binária Braille (6 pinos) ocorrem na memória temporária do navegador (*client-side*), sem uso de `localStorage`. Ao atualizar ou fechar a aba, o texto desaparece automaticamente, o que protege a privacidade do leitor em computadores compartilhados de escolas e bibliotecas.

---

### 4. Segurança em Nível de Produção (Row Level Security - RLS)

Mesmo fora do fluxo ativo do MVP, o banco conta com políticas granulares de **RLS** habilitadas em todas as tabelas:

- **Bloqueio de leitura anônima (`SELECT`):** Visitantes não autenticados (`anon`) podem apenas registrar novos pedidos ou doações (`INSERT`), sem permissão para consultar dados da tabela `pedidos`. Isso impede o vazamento de nomes, e-mails, telefones e endereços.
- **Isolamento por titular (`auth.uid()`):** Usuários autenticados acessam e editam exclusivamente os próprios registros nas tabelas `usuarios`, `pedidos` e `dispositivos`.
- **Proteção contra IDOR:** A cláusula `WITH CHECK` na inserção de pedidos impede que requisições externas vinculem um pedido ao identificador de outro usuário.

---

### 5. Estrutura DDL (PostgreSQL / Supabase)

```sql
-- ============================================================================
-- 1. LIMPEZA DAS TABELAS ANTERIORES
-- ============================================================================
DROP TABLE IF EXISTS public.arquivos CASCADE;
DROP TABLE IF EXISTS public.nota_fiscal CASCADE;
DROP TABLE IF EXISTS public.dispositivos CASCADE;
DROP TABLE IF EXISTS public.pedidos CASCADE;
DROP TABLE IF EXISTS public.perfis CASCADE;
DROP TABLE IF EXISTS public.usuarios CASCADE;

-- ============================================================================
-- 2. TABELA DE USUÁRIOS (SINCRONIZADA COM SUPABASE AUTH)
-- Obs: As senhas ficam armazenadas com hash criptográfico em auth.users,
-- nunca em texto puro nas tabelas públicas.
-- ============================================================================
CREATE TABLE public.usuarios (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    nome_completo VARCHAR(150) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    telefone VARCHAR(20),
    criado_em TIMESTAMPTZ NOT NULL DEFAULT now(),
    atualizado_em TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================================
-- 3. TABELA DE PEDIDOS (COMPRA PARA SI OU DOAÇÃO DE DISPOSITIVO)
-- ============================================================================
CREATE TABLE public.pedidos (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    usuario_id UUID REFERENCES public.usuarios(id) ON DELETE SET NULL,
    tipo_pedido VARCHAR(20) NOT NULL CHECK (tipo_pedido IN ('compra', 'doacao')),
    
    -- Dados do solicitante / doador
    nome_completo VARCHAR(150) NOT NULL,
    email VARCHAR(150) NOT NULL,
    telefone VARCHAR(20),
    quantidade INT NOT NULL DEFAULT 1 CHECK (quantidade >= 1),
    
    -- Endereço de entrega (obrigatório apenas quando tipo_pedido = 'compra')
    cep VARCHAR(9),
    rua VARCHAR(150),
    numero VARCHAR(20),
    complemento VARCHAR(100),
    bairro VARCHAR(100),
    cidade VARCHAR(100),
    uf CHAR(2),
    
    -- Campos específicos para doação
    mensagem_doacao TEXT,
    doacao_anonima BOOLEAN NOT NULL DEFAULT false,
    
    -- Controle do pedido
    status VARCHAR(30) NOT NULL DEFAULT 'confirmado' 
        CHECK (status IN ('pendente', 'confirmado', 'enviado', 'entregue', 'cancelado')),
    criado_em TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    -- Regra de integridade: exige endereço completo apenas em compras
    CONSTRAINT chk_endereco_compra CHECK (
        tipo_pedido = 'doacao' OR (
            cep IS NOT NULL AND 
            rua IS NOT NULL AND 
            numero IS NOT NULL AND 
            cidade IS NOT NULL AND 
            uf IS NOT NULL
        )
    )
);

-- ============================================================================
-- 4. TABELA DE DISPOSITIVOS E CÓDIGOS DE ATIVAÇÃO (XXXX-XXXX)
-- ============================================================================
CREATE TABLE public.dispositivos (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    pedido_id BIGINT NOT NULL REFERENCES public.pedidos(id) ON DELETE CASCADE,
    usuario_id UUID REFERENCES public.usuarios(id) ON DELETE SET NULL,
    codigo_ativacao VARCHAR(9) NOT NULL UNIQUE,
    numero_serie VARCHAR(50) UNIQUE,
    modelo VARCHAR(50) NOT NULL DEFAULT 'LiBraille v1',
    ativado BOOLEAN NOT NULL DEFAULT false,
    ativado_em TIMESTAMPTZ,
    criado_em TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================================
-- 5. ÍNDICES PARA PERFORMANCE DE CONSULTA
-- ============================================================================
CREATE INDEX idx_pedidos_usuario_id ON public.pedidos(usuario_id);
CREATE INDEX idx_pedidos_email ON public.pedidos(email);
CREATE INDEX idx_dispositivos_usuario_id ON public.dispositivos(usuario_id);
CREATE INDEX idx_dispositivos_pedido_id ON public.dispositivos(pedido_id);

-- ============================================================================
-- 6. SEGURANÇA DE NÍVEL DE PRODUÇÃO: ROW LEVEL SECURITY (RLS)
-- ============================================================================
ALTER TABLE public.usuarios ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.pedidos ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.dispositivos ENABLE ROW LEVEL SECURITY;

-- ----------------------------------------------------------------------------
-- Políticas para PUBLIC.USUARIOS (Isolamento total por auth.uid)
-- ----------------------------------------------------------------------------
CREATE POLICY "Usuarios visualizam apenas o proprio perfil"
    ON public.usuarios
    FOR SELECT
    TO authenticated
    USING (auth.uid() = id);

CREATE POLICY "Usuarios criam apenas o proprio perfil"
    ON public.usuarios
    FOR INSERT
    TO authenticated
    WITH CHECK (auth.uid() = id);

CREATE POLICY "Usuarios atualizam apenas o proprio perfil"
    ON public.usuarios
    FOR UPDATE
    TO authenticated
    USING (auth.uid() = id)
    WITH CHECK (auth.uid() = id);

CREATE POLICY "Usuarios excluem apenas o proprio perfil"
    ON public.usuarios
    FOR DELETE
    TO authenticated
    USING (auth.uid() = id);

-- ----------------------------------------------------------------------------
-- Políticas para PUBLIC.PEDIDOS (Proteção contra vazamento de dados pessoais)
-- ----------------------------------------------------------------------------
CREATE POLICY "Qualquer solicitante pode registrar pedido ou doacao"
    ON public.pedidos
    FOR INSERT
    TO anon, authenticated
    WITH CHECK (usuario_id IS NULL OR usuario_id = auth.uid());

CREATE POLICY "Usuarios autenticados visualizam apenas seus pedidos"
    ON public.pedidos
    FOR SELECT
    TO authenticated
    USING (
        auth.uid() = usuario_id 
        OR (auth.jwt() ->> 'email') = email
    );

-- ----------------------------------------------------------------------------
-- Políticas para PUBLIC.DISPOSITIVOS (Acesso restrito ao dono do hardware)
-- ----------------------------------------------------------------------------
CREATE POLICY "Usuarios visualizam apenas seus proprios dispositivos"
    ON public.dispositivos
    FOR SELECT
    TO authenticated
    USING (auth.uid() = usuario_id);

CREATE POLICY "Usuarios atualizam apenas seus proprios dispositivos"
    ON public.dispositivos
    FOR UPDATE
    TO authenticated
    USING (auth.uid() = usuario_id)
    WITH CHECK (auth.uid() = usuario_id);
```