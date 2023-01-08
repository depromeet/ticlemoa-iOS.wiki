# 발생한 문제

<img width=300 height=600 src="https://user-images.githubusercontent.com/81242125/211202564-1e91a5ad-aeb5-4b8f-932e-f3d62eea6ee4.gif">

- confirmationDialog에서 어떤 버튼을 눌러도 무조건 View가 pop됨

<br>

# 해결

- NavigationView 내에 TabView가 있는게 문제였음

<img src="https://user-images.githubusercontent.com/81242125/211202869-478c2787-5332-4ccb-a638-7a084da955cf.jpeg">

<br>

# 참고자료

[stackOverflow](https://stackoverflow.com/questions/74162743/interacting-with-a-confirmationdialog-or-alert-is-causing-the-parent-view-to-pop#comment130939295_74162743)