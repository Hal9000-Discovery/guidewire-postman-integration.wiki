# JSON Analysis with jq

Newman result files can be large.  
`jq` is used to extract meaningful insights.

---

## Common jq Queries

### Overall test summary
```bash
jq '.run.stats' newman-results.json

Failed assertions
jq '.run.executions[] | select(.assertions[]?.error != null)' newman-results.json

Non-200 responses
jq '.run.executions[] | select(.response.code != 200)' newman-results.json

jq enables precision analysis instead of manual inspection.

---

## 📄 Page 9  
### **Local AI with LM Studio**

```markdown
# Local AI with LM Studio

LM Studio is used to run Large Language Models locally.

---

## Why Local AI

- No data leaves the machine
- No API keys
- No compliance risk
- Full control over prompts and models

---

## Model Usage

Local LLaMA models are used for:

- Test result analysis
- Coverage gap identification
- Edge case discovery

AI is advisory only.





