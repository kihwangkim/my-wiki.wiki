## 2PL
* the most common theme for enforcing conflict serializability<br>
* a concurrency control method that guarantees serializability<br>
* Expanding phase : locks are acquired and no locks are released.<br>
* Shrinking phase : locks are released and no locks are acquired.<br>
* Alternative schemes _optimistically_ let transactions move forward, and either abort or _repair_ them when conflicts are detected.
<img width="692" alt="image" src="https://user-images.githubusercontent.com/38209976/43629369-0270a1a0-9738-11e8-97d7-9787eadab460.png">
* How can 2PL guarantees conflict serializability?

### cascading abort problem
* ex) rollback of T1 requires rollback of T2

