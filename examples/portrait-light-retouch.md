# Portrait Visible-Polish Example

## User Request

```text
$photo-retouch-pro 处理一下这张旅行人像，要明显更好看，但别改脸和景区文字
```

## Decision

- Mode: `travel-portrait`
- Intensity: `visible-polish`
- Aesthetic intent: warm, clean travel portrait with the person as the first visual anchor.

## Key Operations

| Area | Operation | Expected result | Preserve |
| --- | --- | --- | --- |
| Face and body | Correct green cast, lift local exposure, recover skin color | Person reads first | Identity, expression, pose |
| White clothing | Recover highlights and fabric folds | Cleaner material detail | Clothing design |
| Background foliage | Reduce green competition and microcontrast | More subject separation | Trees and weather facts |
| Architecture and signs | Balance tone without generative redraw | Context remains legible | Text and structure |

## Acceptance

At 25-33% zoom, the person must become easier to notice, skin and clothing must look cleaner, and the background must remain believable. Reject any result with changed facial detail, warped text, cutout halos, or globally radioactive color.
