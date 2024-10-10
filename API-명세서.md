# 🚀 유저(User)

## 📌 콘서트

### ⚙️ 콘서트 조회

| METHOD | URL | DESC |
|--------|--------|--------|
| GET | /api/v1/concert/concerts?available=true | 예약 여부에 맞는 모든 콘서트 조회 |

[ Request ]
```
{

}
```

[ Response ]
```
{
    success: true
    msg:
    data : {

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

[ Response ]
```
{
    success: true
    msg:
    data : {

    }
}
```

## 📌 좌석

### ⚙️ 좌석 조회

| METHOD | URL | DESC |
|--------|--------|--------|
| GET | /api/v1/seat/{scheduleId} | 예약 콘서트 좌석 조회 |

[ Request ]
```
{

}
```

[ Response ]
```
{
    success: true
    msg:
    data : {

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

[ Response ]

```
{
    success: true
    msg:
    data : {

    }
}
```

***

## 📌 포인트

### ⚙️ 포인트 조회

| METHOD | URL | DESC |
|--------|--------|--------|
| GET | /api/v1/point/{userId} | 유저 포인트 조회 |

[ Request ]
```
{

}
```

[ Response ]
```
{
    success: true
    msg:
    data : {

    }
}
```

***

### ⚙️ 포인트 충전

| METHOD | URL | DESC |
|--------|--------|--------|
| PUT | /api/v1/point | 유저 포인트 충전 |

[ Request ]
```
{
    "userId": 유저 아이디
}
```

[ Response ]
```
{
    success: true
    msg:
    data : {

    }
}
```





// ================== 이건 지우기 ==================
| METHOD | URL | DESC |
|--------|--------|--------|
||||

[ Request ]
```
{

}
```

[ Response ]
```
{
    success: true
    msg:
    data : {

    }
}
```