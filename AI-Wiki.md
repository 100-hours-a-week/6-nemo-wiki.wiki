<details>
<summary><h3>목차</h3></summary>

- [1. 모델 API 설계](모델-API-설계)
- [2. 모델 추론 성능 최적화](모델-추론-성능-최적화)
  - [MVP용 Gemini API](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/MVP-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%A0%95%EB%A6%AC)
  - [텍스트 생성 로컬 모델](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%B5%9C%EC%A0%81%ED%99%94-V2-%EC%9D%B4%EC%83%81-%EC%84%A4%EA%B3%84)
  - [임베딩 로컬 모델](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EC%9E%84%EB%B2%A0%EB%94%A9-%EB%A1%9C%EC%BB%AC-%EB%AA%A8%EB%8D%B8)
- [3. 서비스 아키텍처 모듈화](서비스-아키텍처-모듈화)
  - [V1 상세 보기 (MVP 기반 구조)](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-V1-%EC%84%A4%EA%B3%84-(MVP))
  - [V2 상세 보기 (RAG + Guardrail 구조)](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-V2-%EC%84%A4%EA%B3%84)
  - [V3 상세 보기 (최적화 + 캐싱 구조)](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-V3-%EC%84%A4%EA%B3%84)
- [4. LangChain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%9D%90%EB%A6%84-%EC%84%A4%EA%B3%84)
- [5. RAG 적용 설계](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/RAG-(Retrieval-Augmented-Generation)-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84)
- [6. MCP (모델 컨텍스트 프로토콜) 활용 설계](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/6-%EB%8B%A8%EA%B3%84:-MCP(Model-Context-Protocol)-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)
- [7. 서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/7-%EB%8B%A8%EA%B3%84:-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)
  - [Version 1 (MVP)](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84-%5BV1%5D)
  - [Version 2](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84-%5BV2%5D)
  - [Version 3](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84-%5BV3%5D)
- [8. 최종 통합 설계 및 회고](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/8-%EB%8B%A8%EA%B3%84:-%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)
  - [최종 통합된 서비스 아키텍처 다이어그램 및 설명](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%ED%86%B5%ED%95%A9%EB%90%9C-AI-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%8B%A4%EC%9D%B4%EC%96%B4%EA%B7%B8%EB%9E%A8-%EB%B0%8F-%EC%84%A4%EB%AA%85)
  - [모델 선정 및 최적화](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EC%84%A0%EC%A0%95-%EB%B0%8F-%EC%B5%9C%EC%A0%81%ED%99%94)
  - [LangChain 기반 멀티스텝 구현](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/3.-LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D)
  - [RAG 설계](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/RAG-%EC%84%A4%EA%B3%84-%ED%83%80%EB%8B%B9%EC%84%B1-%EC%A2%85%ED%95%A9-%ED%8F%89%EA%B0%80)
  - [MCP 설계 (미사용)](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/6.-MCP-%EC%84%A4%EA%B3%84)
  - 회고
    - [회고 - lillian](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%ED%9A%8C%EA%B3%A0-%E2%80%90-lillian) 
    - [회고 - romi](회고-romi)

</details>

***


### 1. [모델 API 설계](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/%5BAI%5D-Model-API-%EC%84%A4%EA%B3%84)

---

### 2. [모델 추론 성능 최적화](모델-추론-성능-최적화)

---

### 3. [서비스 아키텍처 모듈화](서비스-아키텍처-모듈화)

---

### 4. [LangChain 기반 멀티스텝 AI 구현 검토](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%9D%90%EB%A6%84-%EC%84%A4%EA%B3%84)

---

### 5. [RAG 적용 설계](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/RAG-(Retrieval-Augmented-Generation)-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84)

---

### 6. [MCP (모델 컨텍스트 프로토콜) 활용 설계](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/6-%EB%8B%A8%EA%B3%84:-MCP(Model-Context-Protocol)-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)

---

### 7. [서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/7-%EB%8B%A8%EA%B3%84:-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)

---

### 8. [최종 통합 설계 및 회고](https://github.com/100-hours-a-week/6-nemo-wiki/wiki/8-%EB%8B%A8%EA%B3%84:-%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)
