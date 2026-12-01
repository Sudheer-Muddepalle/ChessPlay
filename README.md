# Online Chess (Spring Boot + WebSocket)

Two players, two phones, same room code.

## Run locally
    mvn spring-boot:run
Open http://<your-computer-ip>:8080 on both phones (same Wi-Fi), enter the same room code.
First player in is White; after each finished game the colours swap.

## Deploy (Render)
Push this folder to GitHub, create a Render Web Service, language = Docker. No other settings needed.
Render sets PORT automatically; the app reads it.

## Rules implemented
All legal moves, check/checkmate/stalemate, castling, en passant, promotion (you choose the piece),
insufficient material, 50-move rule, threefold repetition, resignation. The server validates every move.
