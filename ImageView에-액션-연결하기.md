#ImageView를 버튼처럼.. 
imageView는 addTarget 메소드가 없어서 별도로 제스쳐 이벤트를 연결시켜주어야 한다.  
아래처럼 코딩하면 imageView를 버튼처럼 사용할 수 있다.
아래 예제는 imageView 뿐만 아니라 textField의 키보드를 해제시키기 위한 역할도 같이 하는 메소드이다.

        //
        // dismiss keyboard를 위해 호출되는 메소드
        // 본 클래스의 viewDidLoad 마지막 부분에 두 줄 추가
        // let dismissTap = UITapGestureRecognizer(target: self, action: #selector(handleTap))
        // self.view.addGestureRecognizer(dismissTap)
        //
        func handleTap(sender: UITapGestureRecognizer) {
            debugPrint("touchesBegan")
            
            // 제스쳐가 끝났는지 확인 후 코드 진행
            if sender.state == .Ended {
                if let af = activeField {
                    af.endEditing(true)
                }
                
                if let imageView = sender.view as? UIImageView {
                    debugPrint("imageView = \(imageView)")
                    let indexPath = NSIndexPath(forRow: 0, inSection: 1)
                    collectionView.scrollToItemAtIndexPath(indexPath, atScrollPosition: .Top, animated: true)
                }
            }
            
        }
