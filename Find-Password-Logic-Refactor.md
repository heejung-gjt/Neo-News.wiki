### 비밀번호 찾기 리팩토링 한 이유

<br>

각각의 view의 가독성이 좋지 않아 로직의 흐름을 읽기 힘들었다. 

<br>

> 리팩토링 전 

- 적절한 띄어쓰기가 필요해 보였다
- 이메일을 보내는 로직도 view에 함께 포함되어 있다

```python
class PasswordCheckView(View):

    def post(self, request, *args, **kwargs):
        if request.is_ajax():
            data = self._build_vaild_email(request)
            result = UserService.vaildate_user_email(data)
            if result['error']:
                return JsonResponse(result) 
            auth_num = email_valid_num()
            result['user'].auth = auth_num
            result['user'].save()
            mail_title, message_data, mail_to = UserEmailVerifyService.verify_pwd_user(data.email, auth_num)
            send_email.delay(mail_title, message_data, mail_to)
            context = context_infor(
                    msg='이메일에 인증번호를 발송했습니다!', 
                    error=False, 
                    auth_num=auth_num
                    )
            return JsonResponse(context)

    def _build_vaild_email(self, request):
        data = json.loads(request.body)
        return VaildEmailDto(
            email = data.get('email')
        )
```

<br>

> 리팩토링 후

- 이메일에 인증번호를 보내는 로직은 UserEmailVerifyService class에 메소드로 따로 빼서 로직을 작성했다
- service class에서 인증번호 전송을 성공했을때의 message를 return했다

```python
class FindPasswordEmailView(View):
    '''
    description: 비밀번호 찾으려는 유저의 이메일 유효성 검증, 검증 후 인증번호 이메일로 발송
    '''
    def post(self, request, *args, **kwargs):
        if request.is_ajax():
            data = self._build_vaild_email(request)
            result = UserService.vaildate_user_email(data)

            if result['error']:
                return JsonResponse(result)

            auth_num = email_auth_num()

            result['user'].auth = auth_num
            result['user'].save()

            context = UserEmailVerifyService.send_email_with_auth_num(data.email, auth_num)

            return JsonResponse(context)

    def _build_vaild_email(self, request):
        data = json.loads(request.body)

        return VaildEmailDto(
            email = data.get('email')
        )
```

<br>

> 리팩토링 전

- 네이밍의 수정이 필요해 보였다. ex) get_filters_user
- 조건문의 수정이 필요해 보였다 ex) if user:
- 굳이 쓰지 않아도 되는 로직이 존재했다 ex) json.dumps

```python
class PasswordConfirmView(View):

    def get(self, request, *args, **kwargs):
        context = context_infor(name = request.user.nickname)
        return render(request,'change-password.html',context)

    def post(self, request, *args, **kwargs):
        if request.is_ajax():
            data = self._build_user_confirm_infor(request)
            result = UserEmailVerifyService.certify_num(data.valid_num)
            if result:
                return JsonResponse(result)
            user = UserService.get_filters_user(data)

            if user:
                user.auth = ''
                user.save()
                request.session['auth'] = user.email
                result = json.dumps({'result': user.email})
                context = context_infor(result=result, success=True) 
                return JsonResponse(context)

    def _build_user_confirm_infor(self, request):
        data = json.loads(request.body)
        return UserConfirmDto(
            email=data.get('email'),
            valid_num=data.get('valid_num')
        )
```

<br>

> 리팩토링 후

- 네이밍을 상황에 좀 더 어울리게 변경했다
- 필요하지 않은 if문을 삭제하였고 dumps와 같이 굳이 필요하지 않은 로직을 삭제했다
- if not result['success'] 와 같이 좀 더 가독성 좋은 로직으로 수정했다   

```python
class AuthNumConfirmView(View):
    '''
    description: 인증번호 유효성 검증, 검증 후 비밀번호 변경 view로 이동
    '''
    def get(self, request, *args, **kwargs):
        context = context_info(name=request.user.nickname)

        return render(request,'change-password.html',context)

    def post(self, request, *args, **kwargs):
        if request.is_ajax():
            data = self._build_user_confirm_info(request)
            result = UserEmailVerifyService.verify_num(data)

            if not result['success']:
                return JsonResponse(result)

            user = UserService.get_filter_auth_user(data)

            user.auth = ''
            user.save()

            request.session['auth'] = user.email
            context = context_info(result=user.email, success=True) 

            return JsonResponse(context)

    def _build_user_confirm_info(self, request):
        data = json.loads(request.body)

        return UserConfirmDto(
            email=data.get('email'),
            valid_num=data.get('valid_num')
        )
```

<br>

> 시간이 오래 걸린 이유에 대해서     
- 서비스레이어 로직으로 구현하게 되면서 메서드를 호출해서 사용하다 보니 해당 메서드를 찾아 상황에 맞게 수정하는 과정이 꽤 번거로웠다.    

- 오랜만에 로직을 보게되어 흐름을 이해하는데 시간이 굉장히 많이 걸렸다. 처음부터 네이밍에 신경쓰고 가독성에 신경썼다면 훨씬 시간이 단축되었을 것 같다. 수정하는 내내 네이밍과 가독성에 대한 중요성을 뼈저리게 느끼게 되었다...    

- 기능 구현에만 초점을 맞춰 진행했던 과거를 조금 후회했다. ^^ 수정하는 내내 이건 왜 이렇게 짰을까..? 라는 의문이 드는 로직이 생각보다.. 많았다.
