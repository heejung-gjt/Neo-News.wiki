### 이메일 인증/재인증 로직 리팩토링 한 이유

<br>

인증과 재인증 과정에서 message로 인증 링크를 보내야 하는 과정이 동일했다. 로직이 비슷한 점이 많아 VerifyEmailMixin class 에서 중복 없이 각각의 역할에 맞게 이메일 전송이 이뤄지도록 처리하고 싶었다.   
하지만 실제 이메일 인증이 처리되는 로직은 mixin에서 이뤄지지 않고 있었다. signup view에서 중복된 이메일 전송 로직이 작성되어 있었다.

> SignupView 리팩토링 전   
```python

# user/views.py UserSignupView

if request.is_ajax():
   signup_form = SignupForm(json.loads(request.body))
   if signup_form.is_valid():
      data = self._build_signup_dto(signup_form)
      user = UserService.create(data)
      mail_title, message_data, mail_to = UserEmailVerifyService.verify_email_user(request, user.pk, signup_form.email)
      send_email.delay(mail_title, message_data, mail_to)
      context = context_infor(error='이메일을 인증해 회원가입을 완료하세요!', is_error=False)
      return JsonResponse(context)
```
<br>

> SignupView 리팩토링 후

send_verify_email 메소드에서 이메일 인증과 이메일 재 인증의 처리가 이뤄질 수 있도록 수정했다

```python
    def post(self, request, *args, **kwargs):
        signup_form = SignupForm(json.loads(request.body))

        if request.is_ajax():
            signup_form = SignupForm(json.loads(request.body))
            data = self._build_signup_dto(request)
            
            context = self.send_verify_email(request, data, signup_form, 'new')
            
            return JsonResponse(context)
```


<br>

> 리팩토링 전 로직
 
- 가독성이 떨어진다.
- 예외처리를 중복으로 확인하고 있다.
- 불필요한 값을 인수로 보내고 있다. 
- 회원가입 시 이메일 인증 과정이 mixin을 통해서 이뤄지지 않고 있었다
- resent_email과 change_email의 네이밍이 변경이 필요해 보였다.

```python
class VerifyEmailMixin():
  def send_verification_email(self,request, signup_form, resent_email,change_email, email):
    if signup_form.is_valid():
      if email == 'new':
        signup_data = self._build_signup_dto(signup_form)
        user = UserService.create(signup_data)
        mail_title, message_data, mail_to = UserService.verify_email_user(request, user.pk, signup_form.email)
        send_email.delay(mail_title, message_data, mail_to) 
        context = context_infor(
        msg='이메일을 인증해 회원가입을 완료하세요!',
          error=False
          )
        return context

      elif email == 'again':
        user = User.objects.filter(email = resent_email).first()
        another_user = User.objects.filter(email=change_email).first()
        if not user:
          context = context_infor(msg='회원가입부터 해주세요',error=True)
          return context

        if another_user and another_user != user:
          context = context_infor(msg='이미 회원가입된 이메일입니다. 다른 이메일을 입력해주세요', error=True)
          return context
        
        elif user and user.is_active == False:
          signup_data = self._build_resend_dto(signup_form)
          user = UserService.update(user,signup_data, resent_email)
          mail_title, message_data, mail_to = UserService.verify_email_user(request, user.pk, signup_form.email)# 이메일 인증을 위한 데이터 변수들
          send_email.delay(mail_title, message_data, mail_to) # 이메일 인증을 위한 데이터 tasks로 따로 빼둠, 로딩 시간을 줄이기 위해 , 비동기 처리 (celery-redis기능) 
          context = context_infor(
            msg='이메일을 인증해 회원가입을 완료하세요!',
              error=False
              )
          return context
        
    error = signup_form.non_field_errors()
    if error:
      context = context_infor(
        msg=error,
        error=True
      )
      return context
```

<br>

> 리팩토링 후 

- try ~ except를 사용해 if ~ elif문의 사용을 최소화했다
- 불필요한 값은 제거했다
- 중복되는 예외처리는 제거하고 필요한 예외처리를 추가해주었다
- 적절한 띄어쓰기로 가독성을 높였다

```python
class VerifyEmailMixin():
    def send_verify_email(self, request, dto, form, email):
        try:
            if form.is_valid():
                if email == 'new':
                        user = UserService.create(dto)
                        mail = dto.email

                elif email == 'again':      
                    user = User.objects.get(email=dto.email)
                    resend_email_user = User.objects.get(email=dto.resend_email)
                    
                    if user != resend_email_user:
                        context = context_infor(msg='이메일을 확인해주세요 !', error=True)
                        
                        return context

                    user = UserService.update(dto.email, dto.resend_email)
                    mail = dto.resend_email
                
                mail_title, message_data, mail_to = UserEmailVerifyService.verify_email_user(request, user.pk, mail)
            
                send_email.delay(mail_title, message_data, mail_to)
            
                context = context_infor(msg='이메일을 인증해 회원가입을 완료하세요!', error=False)
            
                return context

            error = form.non_field_errors()

            if error:
                print(error)
                context = context_infor(msg=error, error=True)
                
                return context

        except User.DoesNotExist:
            context = context_infor(msg='회원가입부터 해주세요', error=True)
                        
            return context

```