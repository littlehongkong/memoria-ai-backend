# memoria-ai-backend

Memoria AI의 백엔드 서버입니다. FastAPI와 Uvicorn 기반으로 동작하며, 업로드된 사진과 음성을 AI 파이프라인(GFPGAN, First Order Motion Model, Wav2Lip)으로 처리하여 디지털 추모 영상을 생성합니다.

## 주요 기능
- 프로젝트 생성 및 상태 조회 API (사진·음성 업로드)  
- AI 처리 파이프라인 (얼굴 복원, 애니메이션, 립싱크)  
- 결과물 저장 및 다운로드 엔드포인트  
- AWS S3, RDS 연동 예제 포함  

## 설치 및 실행
```bash
cd memoria-ai-backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```
