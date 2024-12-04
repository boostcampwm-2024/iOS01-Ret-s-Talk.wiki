# ✏️ UITableView : DiffableDataSource 이해하기
## 1. TableView의 잦고 복잡한 변경 요구

### 배경

기존의 테이블 뷰는 `고정됨` `진행 중` `작성완료` 의 세 가지 섹션으로 분리된 **회고 셀**을 관리합니다.

또한 채팅화면에서 회고 고정을 토글할 수 있으며, 뒤로가기 동작을 통해 목록 화면이 나타날 때 **reloadData()** 를 호출하여 테이블을 업데이트하고, 이때 해당 셀은 `고정됨` 섹션으로 이동합니다.

초기 기획에서는 회고 셀의 스와이프 액션이 포함되지 않았기 때문에, **reloadData()** 를 통한 테이블 업데이트가 큰 문제 없이 처리되었습니다. 그러나 **스와이프 액션(고정, 삭제)가 추가**되면서 테이블의 잦은 변경이 예상되었고 성능과 효율을 고려한 개선이 필요해졌습니다.

<br>

### 문제 상황

기존 방식인 **TableViewDataSource**를 사용하여 스와이프 액션으로 고정 또는 고정 취소가 이루어질 경우, 회고목록화면에서 스와이프 액션을 통해 고정 또는 고정취소가 되면 **[변경 전후의 데이터를 비교하여 deleteRow, insertRow를 이용한 배치 연산을 수행]** 하거나, 그렇지 않으면 **[`reloadData()`를 통해 매번 테이블을 초기화]** 해야하므로 불필요한 오버헤드와 복잡한 로직이 발생하는 문제가 있었습니다.

<br>

### 해결 과정

따라서 **DiffableDataSource**를 이용하여 데이터의 스냅샷 방식으로 관리하고, **테이블의 변화만 업데이트**하도록 개선하기로 결정했습니다.

<br>


## 2.DiffableDataSource 적용 후 

### 배경

셀 고정(Pinning) 기능을 구현하면서 특정 동작에 따라 셀 외관 및 스와이프 액션이 동적으로 변경되어야 했습니다. 구체적으로는 다음과 같습니다.

<aside>

- **고정된 회고 셀**: 테두리 스타일이 변경, 스와이프 액션에 고정 해제 버튼 이미지가 표시
- **비고정된 회고 셀**: 일반 테두리 스타일을 유지, 스와이프 액션에 고정 버튼 이미지가 표시

</aside>

<br>

### 문제 상황

그러나 DiffableDataSource를 적용하여 **apply(_:animatingDifferences:)** 메서드를 사용해 diff를 반영한 테이블 업데이트 시, 일부 셀의 외관 스타일이 변경되지 않았고, 스와이프 액션의 버튼 이미지가 업데이트되지 않는 문제가 발생했습니다.

<br>


### 해결 과정

문제를 파악하기 위해 **applySnapshotUsingReloadData(_:)** 메서드를 사용하여 전체 테이블 뷰를 리로드하는 방식을 적용해보았고, **셀 외관과 스와이프 버튼 이미지가 정확히 업데이트**되는 것을 확인했습니다.

따라서 일부 셀만 업데이트하는 과정에서 `고정 상태`와 같은 속성 변화를 누락했다고 판단하게 되었고, DiffableDataSource가 diff를 비교하고 셀을 렌더링하는 등의 작동방식에 대해 학습했습니다.

<br>

<aside>

💡 **DiffableDataSource의 데이터 식별**

DiffableDataSource는 데이터를 비교할 때 각 항목의 고유한 식별 값을 기준으로 비교를 수행합니다. 이 과정에서 항목의 Hash value를 활용하여 데이터의 동일 여부를 판단하게 되며, 이를 위해 `ItemIdentifierType`은 **Hashable 프로토콜**을 준수해야 합니다.

```swift
@MainActor @preconcurrency
class UITableViewDiffableDataSource<SectionIdentifierType, ItemIdentifierType> 
where SectionIdentifierType : Hashable, SectionIdentifierType : Sendable, ItemIdentifierType : Hashable, ItemIdentifierType : Sendable
```

Hashable 프로토콜을 준수하면 객체의 해시 값을 계산할 수 있고, Equatable 프로토콜을 통해 두 객체가 동일한지 여부를 비교할 수 있습니다. 

이때, **객체가 구별될 수 있는 최소한의 정보만을 해시화**하는 것이 중요합니다. 객체의 모든 속성을 해시화할 경우 불필요한 성능 비용이 발생할 수 있으니, 데이터 비교의 효율성을 고려하여 설계하기 바랍니다.

- 예시
    
    ```swift
    extension Retrospect: Hashable {
        func hash(into hasher: inout Hasher) {
            hasher.combine(id)
            hasher.combine(status)
            hasher.combine(isPinned)
        }
        
        static func == (lhs: Retrospect, rhs: Retrospect) -> Bool {
            lhs.id == rhs.id 
            && lhs.status == rhs.status 
            && lhs.isPinned == rhs.isPinned
        }
    }
    ```
    
</aside>

문제 상황에 대해서, DiffableDataSource가 데이터를 비교할 수 있도록 위의 학습내용을 기반으로 해시함수와 Equatable을 적절히 구현하여 예상하는 결과에 도달할 수 있었습니다.

<br>

# 📜 참고 자료

[Apple Developer Documentation | UITableViewDiffableDataSource](https://developer.apple.com/documentation/uikit/uitableviewdiffabledatasource-2euir)