### RedisTemplate 의존성 주입
```
import lombok.RequiredArgsConstructor;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class YourService {

    private final RedisTemplate<String, Object> redisTemplate;

    // 서비스 메서드 구현
}
```
### RedisTemplate을 통한 데이터 저장 및 조회
- 데이터 저장
```
public void saveData(String key, Object value) {
    redisTemplate.opsForValue().set(key, value);
}
```
- 데이터 조회
```
public Object getData(String key) {
    return redisTemplate.opsForValue().get(key);
}
```

### 캐시 활용
- 캐시 설정
```
@Service
@CacheConfig(cacheNames = {"yourCacheName"})
@RequiredArgsConstructor
public class YourService {

    private final YourRepository yourRepository;

    // 서비스 메서드
}
```
- 캐시 사용
```
@Cacheable(key = "#id")
public YourEntity findById(Long id) {
    return yourRepository.findById(id).orElse(null);
}
```

### 배치 저장
```
import lombok.RequiredArgsConstructor;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
@RequiredArgsConstructor
public class BatchService {

    private final RedisTemplate<String, Object> redisTemplate;
    private final YourRepository yourRepository;

    @Scheduled(fixedRate = 60000) // 60초마다 실행
    public void batchInsert() {
        // Redis에서 데이터 가져오기
        List<Object> batchData = redisTemplate.opsForList().range("yourKey", 0, -1);

        if (batchData != null && !batchData.isEmpty()) {
            // 데이터베이스에 저장
            yourRepository.saveAll(batchData);
            // Redis에서 처리한 데이터 삭제
            redisTemplate.delete("yourKey");
        }
    }
}
```
