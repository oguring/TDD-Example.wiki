# TDD
![fig 1. How TDD Works](https://github.com/oguring/TDD-Example/blob/main/assets/How-TDD-Works.png)

TDD에 대해 각 커밋에 맞추어 설명합니다.

[#1](https://github.com/oguring/TDD-Example/pull/1) 의 리뷰를 읽어보면서 TDD를 이해해보아요.

https://github.com/oguring/TDD-Example/actions
해당 기록들이 일주일동안만 보관 가능하므로 pytest 부분만 기록해두었습니다.

## [1번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372148775/jobs/5595234752)
```bash
2022-11-01T19:10:34.2214703Z ##[group]Run source venv/bin/activate
2022-11-01T19:10:34.2214979Z [36;1msource venv/bin/activate[0m
2022-11-01T19:10:34.2215173Z [36;1mpytest tests[0m
2022-11-01T19:10:34.2261030Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T19:10:34.2261256Z env:
2022-11-01T19:10:34.2261492Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T19:10:34.2261801Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T19:10:34.2262087Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T19:10:34.2262365Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T19:10:34.2262642Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T19:10:34.2262921Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T19:10:34.2263139Z ##[endgroup]
2022-11-01T19:10:35.3640248Z ============================= test session starts ==============================
2022-11-01T19:10:35.3641393Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T19:10:35.3642054Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T19:10:35.3642433Z collected 0 items
2022-11-01T19:10:35.3642673Z 
2022-11-01T19:10:35.3642924Z ============================ no tests ran in 0.00s =============================
2022-11-01T19:10:35.3904787Z ##[error]Process completed with exit code 5.
```

## [2번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372679153/jobs/5596389419)
```bash
2022-11-01T20:33:34.8831617Z ##[group]Run source venv/bin/activate
2022-11-01T20:33:34.8831941Z [36;1msource venv/bin/activate[0m
2022-11-01T20:33:34.8832235Z [36;1mpytest tests[0m
2022-11-01T20:33:34.8884383Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T20:33:34.8884715Z env:
2022-11-01T20:33:34.8885046Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:33:34.8885478Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T20:33:34.8885834Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:33:34.8886263Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:33:34.8886644Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:33:34.8886977Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T20:33:34.8887305Z ##[endgroup]
2022-11-01T20:33:35.8955006Z ============================= test session starts ==============================
2022-11-01T20:33:35.8962351Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T20:33:35.8963102Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T20:33:35.8963538Z collected 0 items / 1 error
2022-11-01T20:33:35.8963790Z 
2022-11-01T20:33:35.8964204Z ==================================== ERRORS ====================================
2022-11-01T20:33:35.8964665Z __________________ ERROR collecting tests/test_calculator.py ___________________
2022-11-01T20:33:35.8965300Z ImportError while importing test module '/home/runner/work/TDD-Example/TDD-Example/tests/test_calculator.py'.
2022-11-01T20:33:35.8965877Z Hint: make sure your test modules/packages have valid Python names.
2022-11-01T20:33:35.8966514Z Traceback:
2022-11-01T20:33:35.8974458Z /opt/hostedtoolcache/Python/3.8.14/x64/lib/python3.8/importlib/__init__.py:127: in import_module
2022-11-01T20:33:35.8975044Z     return _bootstrap._gcd_import(name[level:], package, level)
2022-11-01T20:33:35.8975498Z tests/test_calculator.py:1: in <module>
2022-11-01T20:33:35.8975927Z     from calculator.math import Calculator
2022-11-01T20:33:35.8976612Z E   ModuleNotFoundError: No module named 'calculator.math'
2022-11-01T20:33:35.8977064Z =========================== short test summary info ============================
2022-11-01T20:33:35.8977478Z ERROR tests/test_calculator.py
2022-11-01T20:33:35.8977929Z !!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
2022-11-01T20:33:35.8978379Z =============================== 1 error in 0.09s ===============================
2022-11-01T20:33:35.9199244Z ##[error]Process completed with exit code 2.
```

## [3번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372692363/jobs/5596417685)
```bash
2022-11-01T20:35:37.5515511Z ##[group]Run source venv/bin/activate
2022-11-01T20:35:37.5515880Z [36;1msource venv/bin/activate[0m
2022-11-01T20:35:37.5516207Z [36;1mpytest tests[0m
2022-11-01T20:35:37.5568381Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T20:35:37.5568733Z env:
2022-11-01T20:35:37.5569011Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:35:37.5569491Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T20:35:37.5569912Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:35:37.5570289Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:35:37.5570626Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:35:37.5571029Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T20:35:37.5571339Z ##[endgroup]
2022-11-01T20:35:38.9865066Z ============================= test session starts ==============================
2022-11-01T20:35:38.9866144Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T20:35:38.9866935Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T20:35:38.9867709Z collected 1 item
2022-11-01T20:35:38.9867940Z 
2022-11-01T20:35:38.9886805Z tests/test_calculator.py .                                               [100%]
2022-11-01T20:35:38.9888078Z 
2022-11-01T20:35:38.9888481Z ============================== 1 passed in 0.01s ===============================
```

## [4번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372743925/jobs/5596529010)
```bash
2022-11-01T20:43:42.8945777Z ##[group]Run source venv/bin/activate
2022-11-01T20:43:42.8946313Z [36;1msource venv/bin/activate[0m
2022-11-01T20:43:42.8946563Z [36;1mpytest tests[0m
2022-11-01T20:43:42.9005598Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T20:43:42.9005919Z env:
2022-11-01T20:43:42.9006193Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:43:42.9006563Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T20:43:42.9006926Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:43:42.9007259Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:43:42.9007588Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:43:42.9007919Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T20:43:42.9008359Z ##[endgroup]
2022-11-01T20:43:43.3229211Z ============================= test session starts ==============================
2022-11-01T20:43:43.3230891Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T20:43:43.3231628Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T20:43:43.3231929Z collected 1 item
2022-11-01T20:43:43.3232108Z 
2022-11-01T20:43:43.3325356Z tests/test_calculator.py .                                               [100%]
2022-11-01T20:43:43.3325879Z 
2022-11-01T20:43:43.3326067Z ============================== 1 passed in 0.02s ===============================
```

## [5번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372754890/jobs/5596551253)
```bash
2022-11-01T20:45:27.9236645Z ##[group]Run source venv/bin/activate
2022-11-01T20:45:27.9237220Z [36;1msource venv/bin/activate[0m
2022-11-01T20:45:27.9237555Z [36;1mpytest tests[0m
2022-11-01T20:45:27.9294390Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T20:45:27.9294711Z env:
2022-11-01T20:45:27.9295068Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:45:27.9295578Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T20:45:27.9296022Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:45:27.9296423Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:45:27.9296814Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:45:27.9297163Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T20:45:27.9297550Z ##[endgroup]
2022-11-01T20:45:32.9698176Z ============================= test session starts ==============================
2022-11-01T20:45:32.9699525Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T20:45:32.9702271Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T20:45:32.9703027Z collected 1 item
2022-11-01T20:45:32.9704055Z 
2022-11-01T20:45:33.1000630Z tests/test_calculator.py F                                               [100%]
2022-11-01T20:45:33.1001297Z 
2022-11-01T20:45:33.1002122Z =================================== FAILURES ===================================
2022-11-01T20:45:33.1002704Z ___________________________________ test_min ___________________________________
2022-11-01T20:45:33.1003172Z 
2022-11-01T20:45:33.1052725Z     def test_min():
2022-11-01T20:45:33.1053108Z         calc = Calculator()
2022-11-01T20:45:33.1053502Z         assert calc.min(1, 2) == 1
2022-11-01T20:45:33.1053874Z >       assert calc.min(2, 1) == 1
2022-11-01T20:45:33.1054257Z E       assert 2 == 1
2022-11-01T20:45:33.1054698Z E        +  where 2 = <bound method Calculator.min of <calculator.math.Calculator object at 0x7feb16483ee0>>(2, 1)
2022-11-01T20:45:33.1055436Z E        +    where <bound method Calculator.min of <calculator.math.Calculator object at 0x7feb16483ee0>> = <calculator.math.Calculator object at 0x7feb16483ee0>.min
2022-11-01T20:45:33.1055850Z 
2022-11-01T20:45:33.1056048Z tests/test_calculator.py:7: AssertionError
2022-11-01T20:45:33.1056477Z =========================== short test summary info ============================
2022-11-01T20:45:33.1057280Z FAILED tests/test_calculator.py::test_min - assert 2 == 1
2022-11-01T20:45:33.1057843Z  +  where 2 = <bound method Calculator.min of <calculator.math.Calculator object at 0x7feb16483ee0>>(2, 1)
2022-11-01T20:45:33.1058538Z  +    where <bound method Calculator.min of <calculator.math.Calculator object at 0x7feb16483ee0>> = <calculator.math.Calculator object at 0x7feb16483ee0>.min
2022-11-01T20:45:33.1059064Z ============================== 1 failed in 0.14s ===============================
2022-11-01T20:45:33.1305431Z ##[error]Process completed with exit code 1.
```

## [6번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372780207/jobs/5596607027)
```bash
2022-11-01T20:49:40.6170171Z ##[group]Run source venv/bin/activate
2022-11-01T20:49:40.6170881Z [36;1msource venv/bin/activate[0m
2022-11-01T20:49:40.6171107Z [36;1mpytest tests[0m
2022-11-01T20:49:40.6228843Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T20:49:40.6229132Z env:
2022-11-01T20:49:40.6229408Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:49:40.6229751Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T20:49:40.6230084Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:49:40.6230392Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:49:40.6230680Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T20:49:40.6230985Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T20:49:40.6231234Z ##[endgroup]
2022-11-01T20:49:43.5531517Z ============================= test session starts ==============================
2022-11-01T20:49:43.5532807Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T20:49:43.5533420Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T20:49:43.5533866Z collected 1 item
2022-11-01T20:49:43.5561381Z 
2022-11-01T20:49:43.5700192Z tests/test_calculator.py .                                               [100%]
2022-11-01T20:49:43.5700645Z 
2022-11-01T20:49:43.5701790Z ============================== 1 passed in 0.02s ===============================
```

## [7번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372849153/jobs/5596756409)
```bash
2022-11-01T21:00:36.9289457Z ##[group]Run source venv/bin/activate
2022-11-01T21:00:36.9290241Z [36;1msource venv/bin/activate[0m
2022-11-01T21:00:36.9290513Z [36;1mpytest tests[0m
2022-11-01T21:00:36.9364559Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T21:00:36.9364890Z env:
2022-11-01T21:00:36.9365209Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:00:36.9365622Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T21:00:36.9366014Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:00:36.9366383Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:00:36.9366753Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:00:36.9367118Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T21:00:36.9367433Z ##[endgroup]
2022-11-01T21:00:39.9639189Z ============================= test session starts ==============================
2022-11-01T21:00:39.9640080Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T21:00:39.9640660Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T21:00:39.9640958Z collected 2 items
2022-11-01T21:00:39.9641116Z 
2022-11-01T21:00:40.0216212Z tests/test_calculator.py .F                                              [100%]
2022-11-01T21:00:40.0216840Z 
2022-11-01T21:00:40.0217520Z =================================== FAILURES ===================================
2022-11-01T21:00:40.0218459Z ______________________________ test_min_negative _______________________________
2022-11-01T21:00:40.0219148Z 
2022-11-01T21:00:40.0219486Z     def test_min_negative():
2022-11-01T21:00:40.0220234Z         calc = Calculator()
2022-11-01T21:00:40.0220775Z         with pytest.raises(TypeError):
2022-11-01T21:00:40.0221552Z             calc.min("1", 2)
2022-11-01T21:00:40.0222017Z     
2022-11-01T21:00:40.0222751Z         with pytest.raises(TypeError):
2022-11-01T21:00:40.0223271Z >           calc.min(3.4, 2)
2022-11-01T21:00:40.0224422Z E           Failed: DID NOT RAISE <class 'TypeError'>
2022-11-01T21:00:40.0224924Z 
2022-11-01T21:00:40.0225599Z tests/test_calculator.py:18: Failed
2022-11-01T21:00:40.0226184Z =========================== short test summary info ============================
2022-11-01T21:00:40.0227289Z FAILED tests/test_calculator.py::test_min_negative - Failed: DID NOT RAISE <class 'TypeError'>
2022-11-01T21:00:40.0227977Z ========================= 1 failed, 1 passed in 0.07s ==========================
2022-11-01T21:00:40.0568136Z ##[error]Process completed with exit code 1.
```

## [8번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372879544/jobs/5596824697)
```bash
2022-11-01T21:05:00.0224219Z ##[group]Run source venv/bin/activate
2022-11-01T21:05:00.0224911Z [36;1msource venv/bin/activate[0m
2022-11-01T21:05:00.0225238Z [36;1mpytest tests[0m
2022-11-01T21:05:00.0286978Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T21:05:00.0287407Z env:
2022-11-01T21:05:00.0287803Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:05:00.0288231Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T21:05:00.0289067Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:05:00.0289605Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:05:00.0290009Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:05:00.0290405Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T21:05:00.0290824Z ##[endgroup]
2022-11-01T21:05:03.1459395Z ============================= test session starts ==============================
2022-11-01T21:05:03.1460160Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T21:05:03.1460641Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T21:05:03.1460902Z collected 2 items
2022-11-01T21:05:03.1461034Z 
2022-11-01T21:05:03.1719894Z tests/test_calculator.py ..                                              [100%]
2022-11-01T21:05:03.1720361Z 
2022-11-01T21:05:03.1722457Z ============================== 2 passed in 0.03s ===============================
```

## [9번 로그](https://github.com/oguring/TDD-Example/actions/runs/3372926929/jobs/5596919980)
```bash
2022-11-01T21:11:08.6879376Z ##[group]Run source venv/bin/activate
2022-11-01T21:11:08.6880174Z [36;1msource venv/bin/activate[0m
2022-11-01T21:11:08.6880549Z [36;1mpytest tests[0m
2022-11-01T21:11:08.6945535Z shell: /usr/bin/bash --noprofile --norc -e -o pipefail {0}
2022-11-01T21:11:08.6946053Z env:
2022-11-01T21:11:08.6946499Z   pythonLocation: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:11:08.6947013Z   PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib/pkgconfig
2022-11-01T21:11:08.6947520Z   Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:11:08.6948025Z   Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:11:08.6948526Z   Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.8.14/x64
2022-11-01T21:11:08.6948942Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.8.14/x64/lib
2022-11-01T21:11:08.6949352Z ##[endgroup]
2022-11-01T21:11:11.1824320Z ============================= test session starts ==============================
2022-11-01T21:11:11.1826617Z platform linux -- Python 3.8.14, pytest-7.2.0, pluggy-1.0.0
2022-11-01T21:11:11.1828625Z rootdir: /home/runner/work/TDD-Example/TDD-Example
2022-11-01T21:11:11.1829541Z collected 2 items
2022-11-01T21:11:11.1830292Z 
2022-11-01T21:11:11.1957700Z tests/test_calculator.py ..                                              [100%]
2022-11-01T21:11:11.1958871Z 
2022-11-01T21:11:11.1959811Z ============================== 2 passed in 0.02s ===============================
```