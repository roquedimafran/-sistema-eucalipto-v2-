# Sistema de Apontamento - Eucalipto v2.0

## Descrição
Sistema web atualizado para apontamento de pragas e doenças do eucalipto, desenvolvido para funcionar em smartphones iOS e Android. Esta versão inclui opções detalhadas de ocorrências, cálculos corrigidos no módulo Formigas e botão para limpar conteúdo.

## 🆕 **NOVIDADES DA VERSÃO 2.0**

### 📊 **Cálculos Corrigidos - Módulo Formigas:**
- **AC**: Agora calcula **0,5%** da área total (anteriormente 5%)
- **DC**: Agora calcula **0,25%** da área total (anteriormente 2,5%)
- Exemplo: Para 10ha → AC = 500 árvores, DC = 250 árvores

### 🎯 **Opções de Ocorrências Detalhadas:**

#### **Módulo Pragas (15 opções):**
- Cupins, Formigas Cortadeiras, Lagartas Desfolhadoras, Pulgões
- Cochonilhas, Ácaros, Besouros, Brocas, Percevejos, Tripes
- Cigarrinhas, Moscas-das-frutas, Gorgulhos, Minadores, Outros

#### **Módulo Doenças (15 opções):**
- Ferrugem, Oídio, Antracnose, Cancro, Podridão Radicular
- Murcha Bacteriana, Mancha Foliar, Míldio, Fumagina, Gomose
- Bacteriose, Viroses, Nematoides, Podridão do Colo, Outros

#### **Módulo Fauna (14 opções):**
- Mamíferos Silvestres, Aves, Répteis, Anfíbios, Insetos Benéficos
- Aracnídeos, Morcegos, Roedores, Marsupiais, Primatas
- Felinos Silvestres, Canídeos Silvestres, Ungulados, Outros

#### **Módulo Estrada (13 opções):**
- Erosão, Buracos, Drenagem Deficiente, Vegetação Invasora
- Sinalização Danificada, Ponte Danificada, Bueiro Entupido
- Barreira Danificada, Acostamento Irregular, Pavimento Rachado
- Deslizamento, Alagamento, Outros

#### **Módulo AAVC (13 opções):**
- Nascente, Curso d'água, Área Úmida, Vegetação Nativa Remanescente
- Espécie Ameaçada, Corredor Ecológico, Área de Preservação Permanente
- Reserva Legal, Sítio Arqueológico, Área de Recarga de Aquífero
- Habitat Crítico, Zona de Amortecimento, Outros

#### **Módulo Incêndio Florestal (12 opções):**
- Foco de Incêndio Ativo, Área Queimada, Material Combustível Acumulado
- Aceiro Inadequado, Torre de Observação Danificada, Hidrante Danificado
- Estrada de Acesso Bloqueada, Ponto de Captação de Água, Área de Risco Alto
- Linha de Transmissão, Atividade Suspeita, Outros

#### **Módulo Outros (13 opções):**
- Invasão de Propriedade, Caça Ilegal, Corte Ilegal, Lixo/Resíduos
- Vandalismo, Cerca Danificada, Portão Danificado, Placa Danificada
- Equipamento Danificado, Construção Irregular, Atividade Suspeita
- Acidente, Outros

### 🧹 **Botão Limpar Conteúdo:**
- Limpa todos os campos do formulário
- Reseta contadores de árvores e formigueiros
- Remove todos os marcadores do mapa
- Limpa seleções de ocorrências
- Restaura data e hora atuais
- Mantém configurações do sistema

### 📏 **Campo de Área Simplificado:**
- Apenas campo "Área (ha)" - hectares
- Conversões internas automáticas quando necessário
- Interface mais limpa e intuitiva

## Funcionalidades Principais (Mantidas)

### 🏠 **8 Módulos Disponíveis:**
- **Pragas**: Registro de pragas encontradas
- **Doenças**: Registro de doenças identificadas  
- **Fauna**: Registro de fauna observada
- **Estrada**: Apontamentos relacionados a estradas
- **AAVC**: Áreas de Alto Valor de Conservação
- **Incêndio Florestal**: Registro de incêndios
- **Formigas**: Módulo especializado com funcionalidades avançadas
- **Outros**: Registros diversos

### 🐜 **Módulo Formigas (Especializado):**
- **Contador de Árvores**: Sistema de contagem com georreferenciamento
- **Contador de Formigueiros**: Registro de formigueiros com localização
- **Cálculo AC/DC**: Cálculo automático corrigido (0,5% AC / 0,25% DC)
- **Espécies**: Lista completa de formigas cortadeiras da América Latina
- **Recomendações**: NC, D1, D3, D5, CB
- **Condições**: Ativo, Amuado, Morto
- **Cálculo de Sulfluramida**: 8g por m² de formigueiro
- **Marcadores Diferenciados**: Ícones específicos para árvores e formigueiros
- **Geração de KML**: Arquivo para visualização no Google Earth

### 📱 **Funcionalidades Técnicas:**
- **Georreferenciamento**: GPS integrado em todos os módulos
- **Captura de Fotos**: Acesso à câmera do dispositivo
- **Galeria**: Seleção de fotos existentes
- **Exportação Excel**: Geração automática de planilhas
- **Envio por Email**: Envio automático para roque.dimafran@gmail.com
- **Modo Offline**: Funcionamento sem conexão com sincronização posterior
- **Interface Responsiva**: Otimizada para dispositivos móveis

### 📊 **Campos Comuns:**
- Nome da Fazenda
- Número da UP (Unidade de Produção)
- Nome do Técnico
- Área em hectares (ha)
- Data e Hora editáveis
- Campo de observações

## Como Usar

### 1. **Acesso ao Sistema**
- Abra o arquivo `sistema-eucalipto-v2.html` em qualquer navegador
- O sistema funciona offline após o primeiro carregamento
- **URL pública**: https://8080-irueujvhjm6jcgxkd50r9-7ca079df.manusvm.computer/sistema-eucalipto-v2.html

### 2. **Preenchimento de Dados**
1. Selecione o módulo desejado na tela inicial
2. Preencha as informações gerais (fazenda, UP, técnico, etc.)
3. **NOVO**: Selecione as opções de ocorrências específicas
4. Adicione observações específicas
5. Use os botões de ação conforme necessário

### 3. **Módulo Formigas - Uso Avançado**
1. Defina a área total da UP
2. Escolha **AC (0,5%)** ou **DC (0,25%)** para calcular árvores a contar
3. Use "Contar Árvore" para registrar árvores com GPS
4. Use "Contar Formigueiro" para registrar formigueiros
5. Preencha dados específicos do formigueiro
6. Gere arquivo KML para visualização no Google Earth

### 4. **Exportação e Envio**
- **Excel**: Clique em "Excel" para baixar planilha
- **Email**: Clique em "Enviar por Email" para envio automático
- **KML**: (Módulo Formigas) Clique em "Gerar KML" para arquivo do Google Earth

### 5. **🆕 Limpar Conteúdo**
- Clique em "Limpar Conteúdo" para resetar todos os campos
- Confirme a ação no diálogo que aparece
- Todos os dados serão limpos, exceto configurações do sistema

## Tecnologias Utilizadas
- **HTML5**: Estrutura da aplicação
- **CSS3/Tailwind**: Estilização responsiva
- **JavaScript**: Lógica da aplicação
- **Geolocation API**: Georreferenciamento
- **LocalStorage**: Armazenamento offline
- **SheetJS**: Exportação Excel
- **EmailJS**: Envio de emails

## Compatibilidade
- ✅ iOS Safari
- ✅ Android Chrome
- ✅ Desktop (Chrome, Firefox, Safari, Edge)
- ✅ Modo Offline
- ✅ PWA (Progressive Web App)

## Estrutura de Arquivos
```
/
├── sistema-eucalipto-v2.html    # Sistema principal v2.0
├── sistema-completo.html        # Sistema v1.0 (legado)
├── README-v2.md                 # Esta documentação
├── README.md                    # Documentação v1.0
└── todo.md                      # Lista de tarefas do projeto
```

## Configuração de Email
Para configurar o envio de emails:
1. Crie uma conta no EmailJS (https://emailjs.com)
2. Configure um serviço de email
3. Substitua `YOUR_USER_ID` e `YOUR_SERVICE_ID` no código
4. Configure o template de email

## Changelog v2.0

### ✅ **Adicionado:**
- Opções detalhadas de ocorrências em todos os módulos
- Botão "Limpar Conteúdo" com confirmação
- Interface de seleção múltipla para ocorrências

### 🔧 **Corrigido:**
- Cálculo AC: 5% → 0,5% da área total
- Cálculo DC: 2,5% → 0,25% da área total
- Campo de área simplificado (apenas ha)

### 🎨 **Melhorado:**
- Interface mais intuitiva para seleção de ocorrências
- Feedback visual para opções selecionadas
- Responsividade aprimorada para dispositivos móveis

## Suporte e Manutenção
- Sistema desenvolvido para uso em campo
- Funciona offline com sincronização automática
- Interface otimizada para toque em dispositivos móveis
- Dados salvos localmente para segurança

## Versão
**v2.0** - Sistema atualizado com opções detalhadas de ocorrências e cálculos corrigidos

---
*Desenvolvido para apontamento de pragas e doenças do eucalipto*
*Atualizado em 26/07/2025*

