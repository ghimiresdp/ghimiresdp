# सुदिप घिमिरे

🇬🇧 [English](https://github.com/ghimiresdp/ghimiresdp/blob/main/README.md) | 🇳🇵 **नेपाली** | 🇯🇵 [日本語](https://github.com/ghimiresdp/ghimiresdp/blob/main/README.ja.md)

_Sudip Ghimire_ | _ギミレ・スディップ_

![कभर फोटो](res/cover.jpg)

---

- म इलेक्ट्रोनिक्स र IoT को पृष्ठभूमि भएको सफ्टवेयर इन्जिनियर हुँ।
- म ब्याकइन्ड, रियल-टाइम वेब प्रणाली, ब्लकचेन एप्लिकेसन र Rust मा कमान्ड-लाइन टुलहरू बनाउँछु।
- मलाई एप मात्र होइन, टुलहरू बनाउन पनि मन पर्छ — state, sync, शुद्धता र कार्यसम्पादन।

## 🛠️ मुख्य प्रविधि र कार्यक्षेत्र

### 🚀 सिस्टम र कन्करेन्सी

![Rustlang](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

- **मुख्य काम:** `Tokio` सँग async Rust, र कमान्ड-लाइन टुलहरूको निर्माण तथा वितरण।

### 🌐 ब्याकइन्ड र डिस्ट्रिब्युटेड पूर्वाधार

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

- **मुख्य काम:** REST र GraphQL API, माइक्रोसर्भिस, र WebSocket मार्फत रियल-टाइम सहकार्य।

### ⛓️ ब्लकचेन र Web3

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![Optimism](https://img.shields.io/badge/Optimism-FF0420?style=flat-square&logo=optimism&logoColor=white)

- **मुख्य काम:** `Hardhat` प्रयोग गरी `Solidity` स्मार्ट कन्ट्र्याक्ट (ERC-20 र ERC-721) लेख्ने, परीक्षण गर्ने र डिप्लोय गर्ने, तिनलाई वेब एपसँग जोड्ने, र NFT का रूपमा डिजिटल प्रमाणपत्र बनाउने।

### 🔌 इम्बेडेड सिस्टम र IoT

![ESP](https://img.shields.io/badge/Espressif-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberry-pi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)

- **मुख्य काम:** फर्मवेयर विकास, हार्डवेयर र सफ्टवेयरबीचको जडान, सिरियल कम्युनिकेसन इन्टरफेस (`UART`, `SPI`, `I2C`), र सेन्सर एरेको एकीकरण।

### ⚙️ क्लाउड पूर्वाधार र DevOps

![AWS](https://img.shields.io/badge/Amazon_AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

- **AWS:** सर्भरलेस फङ्सन (`Lambda`), कन्टेनर (`ECS`), भर्चुअल मेसिन (`EC2`), सूचना (`SNS`), र इमेल (`SES`)।
- **GCP:** Google Cloud को आधारभूत व्यावहारिक ज्ञान।
- **CI/CD:** GitHub Actions र CircleCI मार्फत प्याकेजहरूको बिल्ड, परीक्षण र रिलिज।
- **अनुगमन:** Datadog मा लग र मेट्रिक्स।
- **कन्टेनर:** Docker मा सर्भिसहरू प्याकेज गर्ने र Linux मा चलाउने।

## 📂 परियोजनाहरू

### 🚀 सिस्टम टुलहरू

#### 🦀 [furl-cli](https://github.com/ghimiresdp/furl-cli)

**_मल्टिथ्रेडेड Async फाइल डाउनलोडर_**

- **मुख्य प्रविधि:** `Rust` | `Tokio` | `Reqwest` | `Indicatif`
- **संरचना:** एउटा लाइब्रेरी क्रेट (`furl-core`) र त्यसमाथि बनेको CLI। ठूला फाइललाई टुक्रा-टुक्रामा (पूर्वनिर्धारित रूपमा बढीमा 10MB) बाँडेर निश्चित आकारको वर्कर पूलमार्फत एकैपटक धेरै टुक्रा डाउनलोड गर्छ।
- **स्थिति:** सक्रिय रूपमा मर्मतसम्भार भइरहेको। Crates.io र WinGet मा उपलब्ध।

#### 🎛️ [tunecraft](https://github.com/ghimiresdp/tunecraft)

**_CLI र TUI सहितको सुरक्षित र उल्टाउन मिल्ने Linux ट्युनिङ_**

- **मुख्य प्रविधि:** `Rust` | `Ratatui` | `Clap` | `systemd` | `sysctl` | `zram`
- **संरचना:** `core`, `tui` र `cli` क्रेटमा विभाजित। ट्युनिङ मोड्युलहरूले सिस्टमलाई पढ्ने मात्र गर्छन् र चाहिएका परिवर्तनहरू फर्काउँछन्। त्यसैले हरेक परिवर्तनलाई diff का रूपमा पहिल्यै हेर्न, स्न्यापसटसहित लागू गर्न र एकै चरणमा उल्टाउन सकिन्छ।
- **स्थिति:** सक्रिय विकासमा। हाल systemd भएका डिस्ट्रोमा मेमोरी सेटिङ र zram समेट्छ। Crates.io मा र x86_64 तथा arm64 का लागि स्ट्याटिक बाइनरीका रूपमा उपलब्ध।

---

### ⛓️ ब्लकचेन

#### 🎓 Learn To Earn ([कन्ट्र्याक्ट](https://github.com/henkaku-center/cit-coin-contract), [वेब एप](https://github.com/henkaku-center/cit-coin-ui))

**_टोकन पुरस्कार र NFT सहितको विकेन्द्रीकृत सिकाइ एप_**

- **मुख्य प्रविधि:** `Solidity` | `Hardhat` | `Next.js` | `ethers` | `wagmi`
- **भूमिका:** डिजाइन, विकास र डिप्लोयमेन्टको नेतृत्व, र दुवै रिपोजिटरीमा सबैभन्दा धेरै योगदान। Chiba Institute of Technology को Henkaku Center का लागि बनाइएको।
- **स्थिति:** पहिले Polygon मा र दोस्रो संस्करणमा Optimism मा डिप्लोय गरिएको।

---

### 📚 सिकाइ सामग्री

#### ⚔️ [rust-raid](https://github.com/ghimiresdp/rust-raid)

**_Rust का एल्गोरिदम, डिजाइन प्याटर्न र कन्करेन्सीका उदाहरणहरू_**

- **मुख्य प्रविधि:** `Rust` | `Tokio`
- **उद्देश्य:** Rust सिक्नेहरूका लागि चलाउन मिल्ने उदाहरणहरू: डेटा स्ट्रक्चर र एल्गोरिदम, डिजाइन प्याटर्न, स्मार्ट पोइन्टर, म्याक्रो, `unsafe`, async टास्क र थ्रेड, साथै केही साना डेमो परियोजना।
- **स्थिति:** स्थिर, बेलाबखत नयाँ सामग्री थपिन्छ।

#### 🐍 [python-perks](https://github.com/ghimiresdp/python-perks)

**_Python कोर्सका नोट, उदाहरण र अभ्यासहरू_**

- **मुख्य प्रविधि:** `Python` | `unittest` | `pytest`
- **उद्देश्य:** आधारभूत कुरादेखि OOP, डेकोरेटर, टाइप हिन्ट र परीक्षणसम्मका नोट र क्विज, साथै प्रचलित एल्गोरिदम, डेटा स्ट्रक्चर र डिजाइन प्याटर्न।
- **स्थिति:** स्थिर, बेलाबखत नयाँ सामग्री थपिन्छ।
