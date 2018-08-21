
## Block定义

## typedef


```objc
typedef NSString *(^NameBlock)(NSString *inputValue);
@property(nonatomic, copy)NameBlock nameBlock;
```


## Block作为参数

* Block作为参数时，注意需要写明入参的名字

```objc
[self appendMsgWithMsgBlock:^NSString *(NSString *receiveMsg) {
    NSString *returnMsg = [receiveMsg stringByAppendingString:@"this is a message send by me."];
    return returnMsg;
} sendMsg:@"你好，"];

- (void)appendMsgWithMsgBlock:(NSString *(^)(NSString *receiveMsg))myBlock sendMsg:(NSString *)sendMsg{
    if (myBlock) {
        NSString *returnMsg =  myBlock(sendMsg);
        NSLog(@"returnMsg = %@", returnMsg);
    }
}
```


