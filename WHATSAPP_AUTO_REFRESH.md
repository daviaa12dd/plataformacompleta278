# Sistema de Atualização Automática do WhatsApp

## 📋 Visão Geral

Este documento descreve o sistema de atualização automática de conversas do WhatsApp através da Evolution API. O sistema garante que as conversas sejam atualizadas em tempo real, mesmo sem histórico prévio.

## 🎯 Objetivo

Manter as conversas do WhatsApp sempre atualizadas automaticamente, sem necessidade de intervenção manual do usuário, funcionando corretamente mesmo ao exportar o projeto para outro ambiente Replit.

## ⚙️ Componentes Principais

### 1. Frontend (React)

**Arquivo**: `src/features/whatsapp-platform/WhatsAppPlatformPage.tsx`

#### Constantes de Configuração

```typescript
// Linhas 45-51
const CONVERSATION_POLLING_INTERVAL = 30000; // 30 segundos - atualização de lista de conversas
const MESSAGE_POLLING_INTERVAL = 5000; // 5 segundos - atualização de mensagens do chat ativo
const LEADS_POLLING_INTERVAL = 10000; // 10 segundos - atualização de status de leads/etiquetas
const CONNECTION_CHECK_INTERVAL = 30000; // 30 segundos - verificação de status de conexão
```

**Como Ajustar**: Edite essas constantes para mudar a frequência de atualização. Valores em milissegundos.

#### Sistema de Polling

O sistema implementa 3 tipos de polling automático:

##### 1. Polling de Conversas (30 segundos)

```typescript
// Linhas 931-952
const startConversationPolling = () => {
  conversationInterval = setInterval(() => {
    if (isPageVisible()) {
      loadRealChats(true, true).catch(err => {
        console.error('❌ [Polling] Erro ao atualizar conversas:', err);
      });
    }
  }, CONVERSATION_POLLING_INTERVAL);
};
```

**Características**:
- ✅ Atualiza **SEMPRE** se a página estiver visível
- ✅ **Independente** do status de conexão do WhatsApp
- ✅ Atualiza silenciosamente (sem toasts/notificações)
- ✅ Continua tentando mesmo se houver erro

##### 2. Polling de Mensagens (5 segundos)

```typescript
// Linhas 957-972
const startMessagePolling = () => {
  messageInterval = setInterval(() => {
    if (isPageVisible() && activeConversationId) {
      loadRealMessages(activeConversationId, true).catch(err => {
        console.error('❌ [Polling] Erro ao atualizar mensagens:', err);
      });
    }
  }, MESSAGE_POLLING_INTERVAL);
};
```

**Características**:
- ✅ Atualiza mensagens do chat ativo a cada 5 segundos
- ✅ Funciona independente do status de conexão
- ✅ Pausa quando nenhum chat está aberto

##### 3. Polling de Leads/Etiquetas (10 segundos)

```typescript
// Linhas 67-101
useEffect(() => {
  const loadLeads = async () => {
    const response = await fetch('/api/leads/whatsapp-status');
    // Atualiza mapa de leads
  };
  
  const intervalId = setInterval(loadLeads, LEADS_POLLING_INTERVAL);
  return () => clearInterval(intervalId);
}, []);
```

**Características**:
- ✅ Sincroniza status dos leads/etiquetas do banco de dados
- ✅ Atualiza automaticamente as etiquetas nas conversas
- ✅ Não depende do Evolution API

### 2. Backend (Express.js)

**Arquivo**: `server/routes/evolution.ts`

#### Endpoint de Status

```typescript
router.get('/status', async (req, res) => {
  const config = getEvolutionConfig(clientId);
  const status = await getInstanceStatus(config);
  res.json({ success: true, status });
});
```

**Arquivo**: `server/lib/evolutionApi.ts` (linhas 52-112)

#### Verificação de Status

```typescript
export async function getInstanceStatus(config: EvolutionConfig): Promise<any> {
  const url = `${baseUrl}/instance/fetchInstances`;
  const instances = await fetch(url);
  const instanceData = instances.find((i: any) => i.name === config.instance);
  
  const connectionStatus = instanceData.connectionStatus || 'close';
  const isConnected = connectionStatus === 'open' && !!instanceData.ownerJid;
  
  return {
    instance: {
      state: isConnected ? 'open' : connectionStatus
    }
  };
}
```

## 🔧 Como Funciona

### Fluxo de Atualização

```
[Página Visível] → [Polling Ativo]
     ↓
[30s] → Buscar Conversas da Evolution API
     ↓
[Converter para formato do app]
     ↓
[Enriquecer com dados de leads]
     ↓
[Atualizar UI]
     ↓
[Repetir após 30s]
```

### Detecção de Visibilidade

O sistema pausa automaticamente quando a aba não está visível para economizar recursos:

```typescript
const isPageVisible = () => !document.hidden;

document.addEventListener('visibilitychange', handleVisibilityChange);
```

Quando a aba volta a ficar visível, atualiza imediatamente todas as conversas.

## 🚀 Mudanças Implementadas

### Antes (Problema)

```typescript
// ❌ PROBLEMA: Só atualizava se connectionState?.connected === true
if (isPageVisible() && connectionState?.connected) {
  loadRealChats(true, true);
} else {
  console.log('⏸️ Pausado - desconectado');
}
```

**Impacto**: Se o Evolution API estivesse desconectado ou houvesse erro ao verificar status, o polling PARAVA completamente e as conversas nunca atualizavam.

### Depois (Solução)

```typescript
// ✅ SOLUÇÃO: Atualiza SEMPRE se página visível
if (isPageVisible()) {
  const statusInfo = connectionState?.connected ? '(Conectado)' : '(Tentando conectar)';
  console.log(`🔄 [Polling] Auto-atualizando... ${statusInfo}`);
  loadRealChats(true, true).catch(err => {
    console.error('❌ Erro:', err);
    // Continua tentando no próximo ciclo
  });
}
```

**Benefícios**:
- ✅ Atualiza mesmo sem verificação de status
- ✅ Continua tentando mesmo com erros
- ✅ Não depende de configurações externas
- ✅ Funciona em qualquer ambiente

## 📝 Logs e Debug

### Logs Importantes

```
🔄 [Polling] Auto-atualizando conversas silenciosamente... (Conectado)
💬 [Polling] Atualizando mensagens do chat ativo silenciosamente... (Conectado)
🔄 [Polling] Leads atualizados: 15 leads
👁️ Aba visível - retomando polling e atualizando dados imediatamente...
⏸️ [Polling] Pausado - página oculta
```

### Como Monitorar

Abra o Console do Navegador (F12) e procure por:
- `[Polling]` - Informações sobre o polling automático
- `[LeadsMap Changed]` - Quando leads são atualizados
- `[Component Mount]` - Quando o componente é montado

## 🔄 Exportação para Outro Replit

### O que é automaticamente preservado:

1. ✅ Todas as constantes de configuração no código
2. ✅ Lógica de polling automático
3. ✅ Tratamento de erros
4. ✅ Sistema de cache
5. ✅ Detecção de visibilidade
6. ✅ Logs para debug

### Checklist pós-exportação:

- [ ] Verificar se Evolution API está configurado (Configurações)
- [ ] Verificar se as conversas estão atualizando (Console do navegador)
- [ ] Confirmar que os logs `[Polling]` aparecem a cada 30 segundos
- [ ] Testar abertura de um chat (deve atualizar a cada 5 segundos)

## ⚠️ Possíveis Problemas e Soluções

### Problema: "Conversas não atualizam"

**Diagnóstico**:
1. Abra Console do navegador (F12)
2. Procure por logs `[Polling]`
3. Verifique se aparecem erros

**Soluções**:
- Se vê `❌ [Polling] Erro:` → Evolution API pode não estar configurado ou offline
- Se não vê logs de polling → Verifique se `useRealData` está true
- Se vê `⏸️ Pausado` → Aba pode estar oculta, clique na aba para ativar

### Problema: "Evolution API não configurado"

**Solução**:
1. Vá em Configurações (ícone de engrenagem)
2. Configure Evolution API URL, API Key e Instance Name
3. Salve as configurações
4. Recarregue a página do WhatsApp

### Problema: "Muitas requisições / Performance ruim"

**Solução**: Ajuste os intervalos de polling no arquivo `WhatsAppPlatformPage.tsx`:

```typescript
// Aumentar para reduzir requisições
const CONVERSATION_POLLING_INTERVAL = 60000; // 60 segundos ao invés de 30
const MESSAGE_POLLING_INTERVAL = 10000; // 10 segundos ao invés de 5
```

## 📊 Performance

### Requisições por Minuto (configuração padrão):

- **Lista de conversas**: 2 req/min (a cada 30s)
- **Mensagens do chat ativo**: 12 req/min (a cada 5s)
- **Status de leads**: 6 req/min (a cada 10s)
- **Verificação de conexão**: 2 req/min (a cada 30s)

**Total**: ~22 requisições por minuto quando um chat está aberto

### Otimizações Implementadas:

1. ✅ Pausa quando aba está oculta
2. ✅ Polling de mensagens só acontece se há chat ativo
3. ✅ Atualizações silenciosas (sem toasts)
4. ✅ Cache de conversas (5 minutos)
5. ✅ Tratamento de erros sem parar o polling

## 🎓 Lições Aprendidas

1. **Nunca dependa 100% do status de conexão** para funcionalidades críticas
2. **Implemente fallbacks** e continue tentando mesmo com erros
3. **Use logs claros** para facilitar debug em produção
4. **Documente configurações** diretamente no código
5. **Teste em cenários de erro** (API offline, rede lenta, etc)

## 📚 Referências

- Evolution API Documentation: https://doc.evolution-api.com/
- React useEffect: https://react.dev/reference/react/useEffect
- Visibility API: https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API

## ✅ Conclusão

O sistema de atualização automática está implementado e funciona de forma robusta:

- ✅ Atualiza conversas a cada 30 segundos
- ✅ Atualiza mensagens a cada 5 segundos (chat ativo)
- ✅ Funciona independente do status de conexão
- ✅ Tratamento de erros robusto
- ✅ Otimizado para performance
- ✅ Totalmente portável entre ambientes Replit

---

**Última atualização**: 04/11/2025  
**Versão**: 1.0  
**Autor**: Sistema ExecutiveAI Pro
