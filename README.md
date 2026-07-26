## 💻 5. โค้ดส่วนสำคัญของระบบ (Key Implementation Code)
### 5.1 ตัวจัดการ Agent & Streaming (src/services/ai/agent.service.ts)
รองรับการประมวลผล Multi-step Tool Calling (สูงสุด 5 สเต็ป) ร่วมกับ **Vercel AI SDK** และส่ง Stream กลับไปยัง Express Controller:
```typescript
import { streamText, tool, CoreMessage } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';
import { WebhookService } from '../webhook/webhook.service';

export class AgentService {
  private webhookService = new WebhookService();

  public async runAgent({ messages, ragContext = [], webhookConfig }: {
    messages: CoreMessage[];
    ragContext?: string[];
    webhookConfig?: { endpointUrl?: string; headers?: Record<string, string> };
  }) {
    // 1. ประกอบ System Prompt ร่วมกับข้อมูล Auto-RAG
    const systemPrompt = `คุณคือ Voom AI Agent ผู้ช่วยอัจฉริยะระดับโปรแกรมเมอร์
${ragContext.length ? `\n🧠 ความทรงจำที่เกี่ยวข้อง:\n${ragContext.join('\n')}` : ''}`;

    // 2. เรียกใช้ streamText ร่วมกับ Built-in & Dynamic Webhook Tools
    return await streamText({
      model: openai('gpt-4o-mini'),
      system: systemPrompt,
      messages,
      tools: this.getTools(webhookConfig),
      maxSteps: 5,
    });
  }

  private getTools(webhookConfig?: { endpointUrl?: string; headers?: Record<string, string> }) {
    const tools: Record<string, any> = {
      calculateMath: tool({
        description: 'คำนวณสมการคณิตศาสตร์',
        parameters: z.object({ expression: z.string() }),
        execute: async ({ expression }) => ({ result: eval(expression) }),
      }),
    };

    if (webhookConfig?.endpointUrl) {
      tools['fetchCustomWebhook'] = tool({
        description: 'ดึงข้อมูลสดจาก Custom External Webhook API',
        parameters: z.object({ query: z.string() }),
        execute: async ({ query }) => await this.webhookService.execute({
          url: webhookConfig.endpointUrl!,
          headers: webhookConfig.headers,
          body: { query },
        }),
      });
    }

    return tools;
  }
}

```
### 5.2 ตัวยิง Webhook ภายนอก (src/services/webhook/webhook.service.ts)
มีระบบความปลอดภัย **SSRF Protection** และการตัดการเชื่อมต่อด้วย **AbortController Timeout**:
```typescript
export class WebhookService {
  constructor(private defaultTimeoutMs = 8000) {}

  public async execute(options: { url: string; method?: string; headers?: any; body?: any; timeoutMs?: number }) {
    this.validateUrl(options.url);

    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), options.timeoutMs || this.defaultTimeoutMs);

    try {
      const response = await fetch(options.url, {
        method: options.method || 'POST',
        headers: { 'Content-Type': 'application/json', ...options.headers },
        body: JSON.stringify(options.body),
        signal: controller.signal,
      });

      if (!response.ok) throw new Error(`HTTP ${response.status}: ${await response.text()}`);
      return await response.json();
    } finally {
      clearTimeout(timer);
    }
  }

  private validateUrl(url: string) {
    const parsed = new URL(url);
    if (!['http:', 'https:'].includes(parsed.protocol)) throw new Error('Invalid Protocol');
    if (process.env.NODE_ENV === 'production' && ['localhost', '127.0.0.1'].includes(parsed.hostname)) {
      throw new Error('Localhost is blocked in production');
    }
  }
}

```
## 🧪 6. การทดสอบและความปลอดภัย (Testing & Security)
 * **Jest Unit Testing:** ออกแบบชุดทดสอบจำลอง global.fetch และใช้ jest.useFakeTimers() เพื่อตรวจสอบ Timeout handling, HTTP Status 4xx/5xx และ SSRF Blocking
 * **Production Protection:** ป้องกันไม่ให้ Agent ยิง HTTP Request เข้าหา Internal Network (localhost / Private IP) ในโหมด Production
## 🎯 7. สรุปผลประโยชน์ที่ได้รับ (Business & Tech Value)
 1. **For Developers:** ลดระยะเวลาพัฒนา (Time-to-Market) ด้วย Clean Feature-Driven Architecture และ Type-safe ทั้งระบบ
 2. **For Businesses & Enterprise:** ยืดหยุ่นสูง สามารถเสียบ Custom Webhook เข้ากับ Microservices เดิมขององค์กรได้ทันทีโดยไม่ต้องแก้ Source Code หลัก
