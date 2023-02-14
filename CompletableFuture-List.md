```
List<CompletableFuture<Object>> done;

futureAllOf(done).get(); // Лист готовый


private static <T> CompletableFuture<List<T>> futureAllOf(List<CompletableFuture<T>> futures) {
        return futures.stream()
                .collect(collectingAndThen(
                        toList(),
                        cF -> CompletableFuture.allOf(cF.toArray(new CompletableFuture[0]))
                                .thenApply(unused -> cF.stream()
                                        .map(CompletableFuture::join)
                                        .collect(Collectors.toList()))));
    }
```