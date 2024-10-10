# 🚀 유저(User)

## 📌 콘서트(Concert)

### ⚙️ 콘서트 조회

| METHOD | URL | DESC |
|--------|--------|--------|
| GET | /api/v1/concert/concerts?available=true | 예약 여부에 맞는 모든 콘서트 조회 |

[ Request ]
```
{

}
```

[ Response(OK) ]
```
{
    success: true
    msg: "성공"
    data : {
        "concert": {
            "title": 콘서트 제목,
            "singer": 가수명,
            "schedule": {
                "scheduleId": 스케줄 아이디,
                "capacity": 콘서트 정원,
                "reservation_count": 현재 신청 인원,
                "start_time": 예약 시작 날짜,
                "end_time": 예약 종료 날짜
            }
        }
    }
}
```

***

### ⚙️ 콘서트 예약

| METHOD | URL | DESC |
|--------|--------|--------|
| POST | /api/v1/concert/reservation | 콘서트 예약 |

[ Request ]
```
{
    "userId": 유저 아이디
}
```

[ Response(OK) ]
```
{
    success: true
    msg: "성공"
    data : {
        "queueId": 대기열 아이디(uuid)
    }
}
```

## 📌 좌석(Seat)

### ⚙️ 좌석 조회

| METHOD | URL | DESC |
|--------|--------|--------|
| GET | /api/v1/seat/{scheduleId} | 콘서트 모든 좌석 조회 |

[ Request ]
```
{
    
}
```

[ Response(OK) ]
```
{
    success: true
    msg:
    data : {
        "seats": [
            좌석1: {
                "seatId": 좌석 아이디,
                "scheduleId": 스케줄 아이디,
                "userId": 유저 아이디,
                "status": 좌석 상태
            },
            좌석2: {
                ...
            }
        ]
    }
}
```

***

### ⚙️ 좌석 예약

| METHOD | URL | DESC |
|--------|--------|--------|
| POST | /api/v1/seat/reservation | 콘서트 좌석 예약 |

[ Request ]

```
{
    "userId": 유저 아이디,
    "scheduleId": 스케줄 아이디,
    "seatId": 좌석 아이디
}
```

[ Response(OK) ]

```
{
    success: true
    msg:
    data : {
        "payment": {
            "paymentId": 결제 아이디,
            "ticketId": 티켓 아이디
        }
    }
}
```

## 📌 포인트(Point)

### ⚙️ 포인트 조회

| METHOD | URL | DESC |
|--------|--------|--------|
| GET | /api/v1/point/{userId} | 유저 포인트 조회 |

[ Request ]
```
{

}
```

[ Response(OK) ]
```
{
    success: true
    msg:
    data : {
        "point": {
            "point": 현재 포인트
        }
    }
}
```

***

### ⚙️ 포인트 충전

| METHOD | URL | DESC |
|--------|--------|--------|
| PUT | /api/v1/point/charge | 유저 포인트 충전 |

[ Request ]
```
{
    "userId": 유저 아이디,
    "amount": 금액
}
```

[ Response(OK) ]
```
{
    success: true
    msg:
    data : {
        "point_history": {
            "type": 충전,
            "amount": 충전 금액,
            "after_amount": 충전 후 금액
        }
    }
}
```

***

### ⚙️ 포인트 사용

| METHOD | URL | DESC |
|--------|--------|--------|
| PUT | /api/v1/point/spend | 유저 포인트 사용 |

[ Request ]
```
{
    "userId": 유저 아이디
    "amount": 금액
}
```

[ Response(OK) ]
```
{
    success: true
    msg:
    data : {
        "point_history": {
            "type": 사용,
            "amount": 사용 금액,
            "after_amount": 사용 후 금액
        }
    }
}
```

## 📌 결제(Payment)

### ⚙️ 결제 요청

| METHOD | URL | DESC |
|--------|--------|--------|
| PUT | /api/v1/payment | 결제 요청 |

[ Request ]
```
{
    "userId": 유저 아이디,
    "ticketId": 티켓 아이디
}
```

[ Response(OK) ]
```
{
    success: true
    msg:
    data : {
        "payment": {
            "status": 결제 상태
        }
    }
}
```