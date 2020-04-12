# 1. Create the config file
Using Anaconda PowerShell(cmd)
###
    jupyter notebook --generate-config
    ; config 파일이 생겼다라는 메시지가 뜬다. 나의 경우는 C:\Users\msimsi\.jupyter\jupyter_notebook_config.py

# 2. Modify and save config file
`Ctrl + F`로 c.NotebookApp.notebook_dir = ''를 찾아 시작위치를 지정해준다.
###
    c.NotebookApp.notebook_dir = 'F:\\'      <= F:\를 시작위치로 변경하는 경우

* 주의사항 : 주석처리(#) 해제, single quatation('), \ 두개(\\)

# 3. 실행
## 3.1 (방법1) PowerShell(cmd) 상에서
    (base) PS C:\Users\msimsi> jupyter notebook
## 3.2 (방법2) Jupyter notebook 아이콘의 등록정보에서 `"%USERPROFILE%"`을 제거하고 실행한다.