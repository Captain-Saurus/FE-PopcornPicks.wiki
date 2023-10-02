## useHasClickOutSideWithModal()

 **Edit by pangkyu (23.10.03)** <br/>

**훅스 소개** <br/> 
모달창을 켰을 때 다른 영역을 클릭하면 모달이 닫히는 커스텀 훅 

**작성한 이유**<br/>
닫기/확인 버튼 이외에 아무 영역을 터치했을 때 자동으로 닫히는 기능이 있으면 사용자 입장에서 더 간단하게 모달 창을 닫을 수 있으므로 사용자 경험을 높일 수 있다.

**코드 및 사용법**
```ts
// useHasClickOutSideWithModal.ts
import React, { useEffect } from "react";
import { useDispatch } from "react-redux";
import { closeModal } from "../store/modules/modalReducer";

/**
@params wrapperRef 
div에서 ref를 사용한 값을 인자로 받는다. 
*/
const useHasClickOutSideWithModal = (
  wrapperRef: React.RefObject<HTMLDivElement>
) => {
  const dispatch = useDispatch();
  useEffect(() => {
    const handleClickOutSide = (event: any) => {
      if (wrapperRef && !wrapperRef.current?.contains(event.target)) {
        dispatch(closeModal());
      }
    };

    document.addEventListener("mousedown", handleClickOutSide);
    return () => {
      document.removeEventListener("mousedown", handleClickOutSide);
    };
  }, [dispatch, wrapperRef]);
};

export default useHasClickOutSideWithModal;
```
```ts
// 사용할 컴포넌트에서 아래와 같이 사용 

import useHasClickOutSideWithModal from "../hooks/useHasClickOutsideWithModal";

let wrapperRef = useRef<HTMLDivElement | null>(null);
useHasClickOutSideWithModal(wrapperRef);

<ReservationSection ref={wrapperRef}/>
```

**사용 예시 화면**<br/>
![녹음 2023-10-03 014956](https://github.com/Captain-Saurus/FE-PopcornPicks/assets/75983289/b1145abb-d481-4fce-b12b-f54bd9471c70)
