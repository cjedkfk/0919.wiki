# 개발환경 구성

***
### 서버 : tomcat > [https://tomcat.apache.org/download-80.cgi](https://tomcat.apache.org/download-80.cgi)

### 프로그램 언어 : java,jsp >[https://www.oracle.com/technetwork/java/javase/downloads/index.html](https://www.oracle.com/technetwork/java/javase/downloads/index.html)

### 데이터베이스 : mysql >[https://www.mysql.com/downloads/](https://www.mysql.com/downloads/)

***
# 목차

***
1. 메인화면 벤치마킹
1. 게시판리스트
1. 기능개발

***
# 벤치마킹개요
***
### 기본게시판을 익히기위해서 기본 기능에 충실한 사이트를 찾아보았습니다. 

###그 결과 목적이 분명한 와인커뮤니티사이트를 벤치마킹하여 만들게되었습니다.

`2019-11-13` ###진행률 80%

### 개발 범위
* 로그인, 비로그인 상태 구분
* 로그인한 사용자만 게시판 사용 가능
* 댓글 입력 개발
* 조회수 표시하는부분 개발

### 개발 내용
`2019-11-13`로그인 비로그인 상태 비교

`2019-11-13`로그인 된 사용자의 아이디가 작성자에 입력되도록 수정

`2019-11-13`테이블 정보 자동으로 호출되도록 수정

`2019-11-13`댓글 기능 추가

`2019-12-12`조회수 기능 추가

### 시연영상

<video width="320" height="200" controls preload> 
    <source src="와인.mp4"></source> 
    <source src="와인.webm"></source> 
</video>
if(/\.(jpe?g|png|gif)$/i.test(result.source_filename)) {
	temp_code += '<img src="' + result.download_url + '" alt="' + result.source_filename + '" editor_component="image_link" data-file-srl="' + result.file_srl + '" />';
	if (opt.autoinsertImage === 'paragraph') {
		_getCkeInstance(settings.formData.editor_sequence).insertHtml("<p>" + temp_code + "</p>\n", "unfiltered_html");
	} else if (opt.autoinsertImage === 'inline') {
		_getCkeInstance(settings.formData.editor_sequence).insertHtml(temp_code, "unfiltered_html");
	}
}
else if(/\.(mp4|webm)$/i.test(result.source_filename)) {
	temp_code += '<style>video::-internal-media-controls-download-button {display:none;}video::-webkit-media-controls {overflow: hidden !important }video::-webkit-media-controls-enclosure {width: calc(100% + 32px);margin-left: auto;}</style><video src="' + result.download_url + '" width="100%" height="360" controls>비디오 ?</video>';
	if (opt.autoinsertImage === 'paragraph') {
		_getCkeInstance(settings.formData.editor_sequence).insertHtml("<p>" + temp_code + "</p>\n", "unfiltered_html");
	} else if (opt.autoinsertImage === 'inline') {
		_getCkeInstance(settings.formData.editor_sequence).insertHtml(temp_code, "unfiltered_html");
	}
}
