| Feature               | Lombok Annotation      | Description                                                    |
|-----------------------|------------------------|----------------------------------------------------------------|
| Getter                | `@Getter`              | Generates getter methods for fields.                           |
| Setter                | `@Setter`              | Generates setter methods for fields.                           |
| Getter & Setter       | `@Getter @Setter`      | Generates both getter and setter methods for fields.           |
| RequiredArgsConstructor | `@RequiredArgsConstructor` | Generates a constructor with required parameters.          |
| AllArgsConstructor   | `@AllArgsConstructor`  | Generates a constructor with all parameters.                   |
| NoArgsConstructor    | `@NoArgsConstructor`   | Generates a no-argument constructor.                           |
| EqualsAndHashCode    | `@EqualsAndHashCode`   | Generates `equals()` and `hashCode()` methods for the class.   |
| ToString             | `@ToString`            | Generates a `toString()` method for the class.                 |
| Data                  | `@Data`                 | Combines `@Getter`, `@Setter`, `@ToString`, `@EqualsAndHashCode`, and `@RequiredArgsConstructor`. |
| Builder               | `@Builder`              | Implements the builder pattern for creating objects.           |
| Cleanup                | `@Cleanup`              | Automatically closes resources (e.g., streams) after use.      |
| SneakyThrows           | `@SneakyThrows`         | Suppresses checked exceptions and rethrows as unchecked.       |
| val                    | `val`                    | Implicitly infers the type of a local variable.               |
| var                    | `var`                    | Implicitly infers the type of a local variable (Java 10+).    |
