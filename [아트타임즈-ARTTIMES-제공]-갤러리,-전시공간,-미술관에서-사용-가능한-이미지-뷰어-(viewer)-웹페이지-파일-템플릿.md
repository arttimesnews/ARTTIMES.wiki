
갤러리, 전시공간, 미술관에서 사용가능한 이미지 웹페이지 파일 템플릿을 무료로 배포합니다. 첫버전이고 자유롭게 사용하셔도 되며 상업적인 사용도 가능합니다. 다만 제작자에 ARTTIMES를 기재해주시면 되겠습니다. 아래는 소스코드에 대한 기능적인 설명입니다. 

템플릿 소스 코드 위치 : [[소스코드링크] ](https://github.com/arttimesnews/ARTTIMES/blob/178b345cf1465518862d60cd3e481bea9d8c61bd/gallery_artworks)

설명:
HTML:

.gallery-container는 갤러리 아이템을 포함합니다. 각 아이템은 .gallery-item 클래스를 가지며, 클릭 이벤트를 통해 모달을 열 수 있습니다.
#myModal은 이미지를 크게 보여줄 모달 창입니다. 모달 내부에는 닫기 버튼과 .modal-content가 있어 큰 이미지를 표시합니다.
CSS:

스타일은 갤러리 아이템과 모달 창을 꾸미는 데 사용됩니다. 모달은 기본적으로 display: none;으로 설정되어 있고, 이미지 클릭 시 display: block;으로 변경됩니다.
JavaScript:

openModal 함수는 사용자가 갤러리 아이템을 클릭할 때 호출됩니다. 이 함수는 클릭된 아이템의 이미지 경로를 모달에 있는 큰 이미지의 소스로 설정합니다.
closeModal 함수는 모달의 닫기 버튼이 클릭될 때 호출되며, 모달 창을 닫습니다.
이 템플릿은 기본적인 갤러리 기능을 제공하며, 필요에 따라 스타일과 기능을 확장하여 사용할 수 있습니다. 이미지 소스(src)는 실제 이미지 경로로 변경해야 합니다.


Explanation:
HTML:

.gallery-container contains the gallery items. Each item has a .gallery-item class and can open a modal through a click event.
#myModal is the modal window that displays the image in a larger view. Inside the modal, there's a close button and .modal-content to display the large image.
CSS:

Styles are used to decorate the gallery items and the modal window. The modal is initially set to display: none; and changes to display: block; when an image is clicked.
JavaScript:

The openModal function is called when a gallery item is clicked. This function sets the clicked item's image path as the source for the large image in the modal.
The closeModal function is called when the modal's close button is clicked, closing the modal window.
This template provides basic gallery functionality and can be expanded in style and functionality as needed. Image sources (src) need to be replaced with actual image paths.