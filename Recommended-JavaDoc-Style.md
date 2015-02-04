* Use sentence case, eg: "This is an example of sentence case."
* However, do NOT use sentence case if a lowercase letter is the name of something. (eg "true")
* Leave a gap after the description
* Use a full stop after every sentence

### Example 1
```java
        /**
         * Called when the block is right clicked.
         *
         * @param entity The entity that right clicked this object. Most likely a player.
         * @param side The side it was clicked.
         * @param hit The position it was clicked.
         * @return true if the right click action does something.
         */
        public boolean onRightClick(Entity entity, int side, Vector3d hit) {
                return false;
        }
```
