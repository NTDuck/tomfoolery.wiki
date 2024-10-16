#### Of everyone
- Decide on detailed, per-use-case business logic

#### Of **Nguyễn Anh Duy**
> `configurations`
- Implement views *accordingly* in `configurations/monolith/gui/views` i.e. is responsible for *all* `JavaFX` integrations

> todos

#### Of **Nguyễn Tư Đức**
> `core/domain` and `core/usecases`
- Enforce all-encompassing architectural policies
- Model domain, define dataproviders, implement use cases
- Define controllers and presenters in `infrastructures/adapters`
- Implement rudimentary dataproviders in `infrastructures/dataproviders` for demonstration purposes

#### Of **Phạm Trung Hiếu**
> `infrastructures`
- Implement dataproviders in `infrastructures/dataproviders` that meet production requirements

> todos
- Implement `DocumentRepository` and `UserRepository<?>` as cloud databases
- Implement `AuthenticationTokenRepository` using local filesystem