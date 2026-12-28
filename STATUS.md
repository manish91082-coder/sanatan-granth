# स्वार्म की हालत

अपडेट: 28 Dec 2026 06:07 IST (2026-12-28T00:37:55Z). यह मशीन की प्रक्रिया-स्थिति है; कोई त्रुटि-दर या सत्यापन का दावा नहीं।

**लक्ष्य:** P2 pilot: कड़ी को नापना और go/no-go की रिपोर्ट तक पहुँचना (मास्टर योजना §9 P2)। उत्पादन नहीं।

## काम

| काम | step | स्थिति | अगला समय | पिछली बार पूरा | कारण / टिप्पणी |
|---|---|---|---|---|---|
| `isha-e2e` | pilot_e2e · daily | रुका (मॉडल या quota) | 28 Dec 06:12 IST | 27 Dec 06:12 IST | कोई योग्य रचना अभी नहीं बनती (अलग परिवार + योग्य जज + पहले दर्जे का ड्राफ़्टर) |
| `judge-requal` | judge_test · weekly | रुका (मॉडल या quota) | 28 Dec 06:12 IST | 19 Dec 06:56 IST | जज-परीक्षा: कड़ी के जज (roster) अभी सब उपलब्ध नहीं |
| `gita-1-e2e` | pilot_e2e · once | मालिक की ज़रूरत | — | — | लगातार 3 विफलताएँ |
| `gita-2-e2e` | pilot_e2e · once | मालिक की ज़रूरत | — | — | लगातार 3 विफलताएँ |
| `gita-1-e2e-v08` | pilot_e2e · once | मालिक की ज़रूरत | — | — | लगातार 3 विफलताएँ |
| `gita-2-e2e-v08` | pilot_e2e · once | मालिक की ज़रूरत | — | — | लगातार 3 विफलताएँ |

## मॉडल

| मॉडल | स्रोत | परिवार | भूमिका (roster) | अभी | आज के अनुरोध / हमारा हिस्सा |
|---|---|---|---|---|---|
| `gemini-3.5-flash-lite` | google_ai_studio | google | ड्राफ़्ट + जज | रुका: quality → 01 Jan 06:15 IST | 0 / 300 |
| `nvidia/nemotron-3-ultra-550b-a55b:free` | openrouter | nvidia | ड्राफ़्ट + जज | रुका: gone → 29 Dec 05:39 IST | 2 / 40 |
| `baidu/ernie-5.5-flash-preview:free` | openrouter | baidu | जज | रुका: gone → 28 Dec 06:12 IST | 0 / 40 |
| `openai/gpt-oss-120b` | groq | openai | ड्राफ़्ट + जज | रुका: rate_limited → 28 Dec 06:17 IST | 14 / 800 |
| `qwen/qwen3.8-27b` | groq | alibaba-qwen | ड्राफ़्ट | चल सकता है | 0 / 800 |
| `gemma-4-31b-it` | google_ai_studio | google | ड्राफ़्ट | रुका: overloaded → 28 Dec 06:37 IST | 3 / 2000 |
| `gpt-oss-120b` | ovh | openai | जज | रुका: rate_limited → 28 Dec 06:17 IST | 5 / 400 |
| `DeepSeek-V4.1-Flash-1017` | ovh | deepseek | ड्राफ़्ट + जज | चल सकता है | 6 / 400 |
| `Qwen3.5-397B-A17B` | ovh | alibaba-qwen | ड्राफ़्ट + जज | चल सकता है | 1 / 400 |
| `Qwen3.8-27B` | ovh | alibaba-qwen | कोई नहीं | चल सकता है | 0 / 400 |
| `DeepSeek-V3.1` | sambanova | deepseek | कोई नहीं | key नहीं (यह स्रोत अभी जुड़ा नहीं) | 0 / 18 |
| `Meta-Llama-3.3-70B-Instruct` | sambanova | meta | कोई नहीं | key नहीं (यह स्रोत अभी जुड़ा नहीं) | 0 / 18 |

OpenRouter ने बताया: खाते के आज के मुफ़्त अनुरोध 0 (मालिक की दूसरी keys समेत)।

## अभी की रचना

कोई रचना नहीं: कोई योग्य रचना अभी नहीं बनती (अलग परिवार + योग्य जज + पहले दर्जे का ड्राफ़्टर). अगली जाँच: 28 Dec 06:12 IST

## ध्यान चाहिए

- काम `gita-1-e2e` रुका है: लगातार 3 विफलताएँ. अंतिम चक्कर: blocked:run50449822218
- काम `gita-2-e2e` रुका है: लगातार 3 विफलताएँ. अंतिम चक्कर: blocked:run50471321917
- काम `gita-1-e2e-v08` रुका है: लगातार 3 विफलताएँ. अंतिम चक्कर: blocked:run50513517865
- काम `gita-2-e2e-v08` रुका है: लगातार 3 विफलताएँ. अंतिम चक्कर: blocked:run50544972510
- मॉडल `openrouter:baidu/ernie-5.5-flash-preview:free` पर `gone`: key या मॉडल की उपलब्धता देखनी होगी
- मॉडल `openrouter:nvidia/nemotron-3-ultra-550b-a55b:free` पर `gone`: key या मॉडल की उपलब्धता देखनी होगी
