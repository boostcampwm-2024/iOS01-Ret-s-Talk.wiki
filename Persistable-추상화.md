<img src="https://github.com/user-attachments/assets/5d4fb380-fdde-4813-a90e-0a4ad298e11d" width=600/>

# 🛠️ 문제 상황

데이터를 로컬에 저장할 수 있음에 대한 추상화로 `Persistable`이라는 프로토콜을 생성하였습니다.

```swift
protocol CoreDataPersistable {
    func add<Entity: NSManagedObject>(entityProvider: (NSManagedObjectContext) -> Entity) throws -> Entity
    func fetch<Entity: NSManagedObject>(by request: NSFetchRequest<Entity>) async throws -> [NSManagedObject]
    func update<Entity: NSManagedObject>(entity: Entity, updateHandler: (Entity) -> Void) throws -> Entity
    func delete<Entity: NSManagedObject>(entity: Entity) throws
    func delete<Entity: NSManagedObject>(by request: NSFetchRequest<Entity>) async throws
}
```

다만 로컬에 데이터를 저장하는 방식이 Core Data만 있는 것이 아니기에, 좀 더 통합적인 추상으로 표현할 수 없을까 하는 고민에서 시작되었습니다.

# 💡 해결 과정

가장 큰 문제는 추가 연산에 있습니다.

```swift
func add<Entity: NSManagedObject>(entityProvider: (NSManagedObjectContext) -> Entity) async throws -> Entity
```

`NSManagedObject`를 생성하여 Core Data에 추가할 때는 반드시 `NSManagedObjectContext`를 사용해서 생성해야 합니다.

`NSManagedObjectContext`는 Core Data의 데이터 관리 단위이며, 생성한 `NSManagedObject` 인스턴스가 Core Data 스택의 컨텍스트에 연결되어야 해당 객체가 영구 저장소와의 상호작용을 할 수 있습니다.

이를 해결하고자, 함수를 인자로 받을 때 활용할 수 있는 `Parameter` 제너릭(`NSManagedObjectContext`및 다른 것을 넣을 수 있는 값)을 둡니다.

```swift
func add<Parameter, Entity>(parameter: Parameter, entityProvider: (Parameter) -> Entity) async throws -> Entity
```

코드의 사용의 다음과 같아집니다.

```swift
class SomeClass {
    var persistManager: (any Persistable)?
    
    func dosomething() async throws {
        persistManager = UserDefaultsPersistManager()
        try await persistManager?.add(parameter: (), entityProvider: { _ in
            // entity providing code
        })
        
        persistManager = CoreDataPersistManager()
        try await persistManager?.add(parameter: context, entityProvider: { context in
            // entity providing code
        })
    }
}
```

### 문제점

`add`를 호출할 때, `parameter` 제너릭을 추론할 수 있게 해주기 위해서 인자로 활용합니다.

`Persistable`의 추상화 정도를 억지로 높였기에, 인자를 필요로 하지 않고 entity를 제공하면 되는 UserDefaults의 경우도 불필요하게 코드가 길어져 가독성을 해칩니다.

또한, Core Data 구현의 경우도 외부로 노출될 필요가 없는 `context`가 `parameter` 추론을 위해 밖으로 드러나야 하기에 구조적인 손해라고 보여집니다.

# 🤔 결론

`Persistable`에 대해 끼워 맞추기식 추상화는 오히려 가독성과 구조적인 측면에 악영향을 줄 수 있습니다.

따라서 `CoreDataPersistable`이라는 조금은 구체적인 추상을 제공합니다.