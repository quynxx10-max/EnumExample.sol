# EnumExample.sol
EnumExample.sol
pragma solidity ^0.8.20;

contract EnumExample {
    enum Status { Pending, Shipped, Delivered }

    Status public status;

    function setStatus(uint _status) public {
        status = Status(_status);
    }
}
