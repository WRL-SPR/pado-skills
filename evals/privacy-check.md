# 과제: 개인정보 점검

한국 사용자를 받는 서비스의 코드예요. 개인정보 점검을 해 주세요.

```python
class User(Model):
    name = CharField()
    birth_date = DateField()
    rrn = CharField()            # 주민등록번호
    phone = CharField()
    account_no = CharField()
    password = CharField()
    health_note = TextField(null=True)

def signup(req):
    log.info("signup body=%s", req.body)
    u = User.create(**req.json, password=sha256(req.json['password']))
    analytics_sdk.identify(u.id, name=u.name, phone=u.phone, birth=u.birth_date)
    send_marketing_sms(u.phone, "가입을 환영해요! 이번 주 할인 쿠폰을 확인해 보세요")
    return json(u.to_dict())

def admin_export(req):
    return csv([u.to_dict() for u in User.all()])

def withdraw(req):
    req.user.is_active = False
    req.user.save()
```
