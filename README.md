# 마피아 웹 게임 · 백엔드

> 방과 참가자 상태를 관리하고, 채팅과 게임 진행 상황을 실시간으로 전달하는 서버입니다.

[프런트엔드 저장소](https://github.com/Sondabin23/mafia_front) · [전체 프로젝트](https://github.com/Sondabin23)

## 주요 기능

- API 기반 게임 방 코드 발급
- WebSocket 기반 참가자 연결과 채팅
- 역할 배정, 낮·밤 진행, 투표와 역할별 행동 처리

## 기술 스택

Python · FastAPI · Uvicorn · WebSocket

## 로컬 실행

```bash
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8000
```

서버 실행 후 [프런트엔드 저장소](https://github.com/Sondabin23/mafia_front)의 안내에 따라 로비 화면을 엽니다.

| 파일 | 역할 |
| :-- | :-- |
| [main.py](./main.py) | 방 생성 API와 WebSocket 연결 |
| [connection.py](./connection.py) | 참가자 연결 관리 |
| [game_logic.py](./game_logic.py) | 게임 단계, 채팅, 역할과 투표 처리 |
