뉴스의 중복된 기사를 제거해주기 위한 프로젝트를 진행하기 위해 [KoNLPy]()를 설치해야 했다. KoNLPy를 설치하기 위해서는 JDK환경을 필수적으로 설치해야 한다. [KoNLPy 공식 document]()를 보면서 따라했다. 이후 bash에 JAVA_HOME과 PATH 환경설정 또한 입력했다.    

echo로 path가 제대로 설정되었는지도 확인했지만 jupyter에서 konlpy를 실행시키면 아래와 같은 에러가 발생했다   
```python
JVMNotFoundException                      Traceback (most recent call last)
<ipython-input-1-dbc5a1596503> in <module>
..
.
JVMNotFoundException: No JVM shared library file (libjvm.so) found. Try setting up the JAVA_HOME environment variable properly.
```   

3시간정도를 계속 삽질했다.. 자바 버전 문제라는 얘기도 있었고.. 우분투 20.04에서는 설치가 되지 않는다는 얘기도 있었다..(실제로 konlpy가 우분투20.04에서 안정적으로 실행되는지는 확실하게 모르겠다. 지원하지 않는다는 글을 보았다)     

굉장히 어이없는 부분에서 에러가 해결되었다. virtualenv로 가상환경을 만들어 놓고 그 안에 konlpy를 설치하고 java를 설치해주었는데 __가상환경 안에서 jupyter를 따로 install하지 않고 계속 내 컴퓨터 로컬 환경에서 jupyter를 실행시켰다__ 가상환경 속에서 pip install jupyter notebook 설치를 해주어야 되는것을 잊지 말자 

